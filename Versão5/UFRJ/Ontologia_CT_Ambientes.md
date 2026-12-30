---
type: CT_Ambientes
título: Arquivo de consulta do tema CT_Ambientes
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 30/12/2026 15:21:40
---
```yaml

Ontologia:
  Informação:
          DataHora: "30/12/2026 15:04:46"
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

    - Classe: Requisito.Dimensão
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Formais
        Niv4: Requisito.Dimensional
      Definição:
        pt: "Declara especificações dimensionais dos elementos."
        es: "Declara especificaciones dimensionales de los elementos."
        en: "Declare dimensional specifications of the elements."

    - Classe: Requisito.Sítio
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Funcionais
        Niv4: Requisito.Predial
      Definição:
        pt: "Declara especificações de Situação."
        es: "Declara las especificaciones del sitio."
        en: "Declare Site Specifications."

    - Classe: Requisito.Construtivo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Funcionais
        Niv4: Requisito.Predial
      Definição:
        pt: "Declara especificações gerais construtivos do Edifício"
        es: "Declara las especificaciones constructivas."
        en: "Declare Building Specifications"

    - Classe: Requisito.Andar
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

    - Classe: Requisito.Bloco
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Funcionais
        Niv4: Requisito.Predial
      Definição:
        pt: "Declara especificações de Bloco."
        es: "Declara las especificaciones del bloque."
        en: "Declare Block specifications."

    - Classe: Requisito.Ambiente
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

    - Classe: Requisito.Zona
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

    - Classe: Requisito.Parede
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Materialidades
        Niv4: Requisito.Alvenarias
      Definição:
        pt: "Declara especificações de Paredes."
        es: "Declara las especificaciones de los muros."
        en: "Declare the specifications of the walls."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Requisito.Porta
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Materialidades
        Niv4: Requisito.Esquadrias
      Definição:
        pt: "Declara especificações de Portas."
        es: "Declara las especificaciones de las puertas."
        en: "Declare the specifications of the doors."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"

    - Classe: Requisito.Janela
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Materialidades
        Niv4: Requisito.Esquadrias
      Definição:
        pt: "Declara especificações de Janelas."
        es: "Declara las especificaciones de las ventanas."
        en: "Declare the specifications of the windows."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"

    - Classe: Requisito.Material
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Materialidades
        Niv4: Requisito.Materiais
      Definição:
        pt: "Declara especificações de Materiais."
        es: "Declara las especificaciones de materiales."
        en: "Declare material specifications."
      Elementos:
        categoria.revit: "[ OST_Materials ]"
        classe.ifc: "[ IfcMaterial ]"

    - Classe: Requisito.Térmica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Materialidades
        Niv4: Requisito.Térmicos
      Definição:
        pt: "Declara especificações relativas a eficiência térmica."
        es: "Declara especificaciones de eficiencia térmica."
        en: "Declare specifications for thermal efficiency."

    - Classe: Requisito.Acústica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Materialidades
        Niv4: Requisito.Acústicos
      Definição:
        pt: "Declara especificações relativas a eficiência acústica."
        es: "Declara especificaciones relacionadas con la eficiencia acústica."
        en: "Declare specifications relating to acoustic efficiency."

    - Classe: Requisito.Resistência
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Materialidades
        Niv4: Requisito.Estruturais
      Definição:
        pt: "Declara especificações estruturais dos elementos."
        es: "Declara las especificaciones estructurales de los elementos."
        en: "Declare structural specifications of the elements."

    - Classe: Requisito.Incêndio
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Materialidades
        Niv4: Requisito.Segurança
      Definição:
        pt: "Declara especificações de combate a incêndio para atender ao Corpo de Bombeiros."
        es: "Declara especificaciones de extinción de incendios para satisfacer las necesidades del Departamento de Bomberos."
        en: "Declare fire-fighting specifications to meet the needs of the Fire Department."

    - Classe: Requisito.Opcional
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação
        Niv3: Requisitos.Optativos
        Niv4: Requisito.Optativo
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

    - Classe: Andar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Horizontais
        Niv4: Tipo.de.Andar
      Definição:
        pt: "Andar de edifício."
        es: "Planta del edificio."
        en: "Building floor."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Andar.Cobertura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Horizontais
        Niv4: Tipo.de.Andar
      Definição:
        pt: "Andar de cobertura do edifício."
        es: "Planta del edificio."
        en: "Floor of the building."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Andar.Tipo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Horizontais
        Niv4: Tipo.de.Andar
      Definição:
        pt: "Andar tipo do edifício."
        es: "Tipo edificio de planta."
        en: "Floor building type."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Andar.Customizado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Horizontais
        Niv4: Tipo.de.Andar
      Definição:
        pt: "Andar único do edifício. Andares que não são típicos e são projetados sob medida."
        es: "Una sola planta del edificio. Suelos que no son típicos y están diseñados a medida."
        en: "Single floor of the building. Floors that are not typical and are custom-designed."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Andar.Variável
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Horizontais
        Niv4: Tipo.de.Andar
      Definição:
        pt: "Andar único do edifício. Andares que não são típicos."
        es: "Una sola planta del edificio. Suelos que no son típicos."
        en: "Single floor of the building. Floors that are not typical."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Andar.Palco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Horizontais
        Niv4: Tipo.de.Andar
      Definição:
        pt: "Andar único do edifício. Em prédios que tem salas de espetáculos é o andar que contem o palco ou tela de projeção."
        es: "Una sola planta del edificio. En los edificios que tienen salas de conciertos, es el suelo el que contiene el escenario o pantalla de proyección."
        en: "Single floor of the building. In buildings that have concert halls, it is the floor that contains the stage or projection screen."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Andar.Especial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Horizontais
        Niv4: Tipo.de.Andar
      Definição:
        pt: "Andar único do edifício. Identifica o andar que se destaca por sua dupla altura ou alguma característica que o torna único."
        es: "Una sola planta del edificio. Identifica el suelo que destaca por su doble altura o alguna característica que lo hace único."
        en: "Single floor of the building. It identifies the floor that stands out for its double height or some characteristic that makes it unique."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Andar.Técnico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Horizontais
        Niv4: Tipo.de.Andar
      Definição:
        pt: "Andar técnico do edifício."
        es: "Planta técnica del edificio."
        en: "Technical floor of the building."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Andar.Mezanino
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Horizontais
        Niv4: Tipo.de.Andar
      Definição:
        pt: "Andar parcial mais baixo introduzido no pé-direito de um andar, com acesso apenas pelo interior do recinto."
        es: "La parte inferior del suelo se introdujo a la altura del techo de una planta, con acceso solo desde el interior del recinto."
        en: "Lower partial floor introduced at the ceiling height of one floor, with access only from the interior of the enclosure."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Andar.Acesso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Horizontais
        Niv4: Tipo.de.Andar
      Definição:
        pt: "Andar de acesso ao edifício."
        es: "Acceso a la planta del edificio."
        en: "Access floor to the building."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Andar.Subsolo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Horizontais
        Niv4: Tipo.de.Andar
      Definição:
        pt: "Andar do subsolo do prédio."
        es: "Planta baja del edificio."
        en: "Basement floor of the building."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Símbolo.de.Andar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Horizontais
        Niv4: Tipo.de.Andar
      Definição:
        pt: "Elemento simbólico de referência da posição de cada Andar do projeto: o marcador de andar poderá ser declarado com um tipo específco na categoria OST_LevelHeads."
        es: "Elemento simbólico de referencia de la posición de cada planta del proyecto: el marcador de suelo puede declararse con un tipo específico en la categoría OST_LevelHeads."
        en: "Symbolic reference element of the position of each Floor of the project: the floor marker can be declared with a specific type in the category OST_LevelHeads."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Plano.de.Bloco.Fundação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Horizontais
        Niv4: Cota.de.Fundação
      Definição:
        pt: "Plano horizontal dos blocos de fundação do edifício."
        es: "Plano horizontal de los bloques de cimentación del edificio."
        en: "Horizontal plane of the building's foundation blocks."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Plano.de.Estacas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Horizontais
        Niv4: Cota.de.Fundação
      Definição:
        pt: "Plano horizontal das estacas de fundação do edifício."
        es: "Plano horizontal de los pilotes de cimentación del edificio."
        en: "Horizontal plane of the foundation piles of the building."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Gabarito.Freático
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Horizontais
        Niv4: Cota.Gabaritada
      Definição:
        pt: "Gabarito que define o nível superior da zona saturada de água subterrânea ou lençol freático."
        es: "Plantilla que define el nivel superior de la zona saturada de aguas subterráneas o nivel freático."
        en: "Template that defines the upper level of the saturated zone of groundwater or water table."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Gabarito.Subterrâneo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Horizontais
        Niv4: Cota.Gabaritada
      Definição:
        pt: "Gabarito de profundidade. Pode ser usado para definir a cota superior de um projeto subterrâneo, como linha de metrô ou instalações especiais urbanas. Usado como limite de referência de penetração em profundidade para novos projetos."
        es: "Plantilla de profundidad. Puede utilizarse para establecer la elevación superior de un proyecto subterráneo, como líneas de metro o instalaciones especiales urbanas. Se utiliza como límite de referencia de penetración en profundidad para proyectos nuevos."
        en: "Depth template. It can be used to set the upper elevation of an underground project, such as subway line or urban special installations. Used as a reference limit of penetration at depth for new projects."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Gabarito.Aéreo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Horizontais
        Niv4: Cota.Gabaritada
      Definição:
        pt: "Gabarito de altura permitida para realizar voos segurança com UAS (drones). Estabelecido pela ANAC (Agência Nacional de Aviação Civil). Especialmente em regiões próximas a aeroportos."
        es: "El medidor de altura permite realizar vuelos seguros con UAS (drones). Establecido por ANAC (Agencia Nacional de Aviación Civil). Especialmente en las regiones cercanas a los aeropuertos."
        en: "Height gauge allowed to perform safe flights with UAS (drones). Established by ANAC (National Civil Aviation Agency). Especially in regions close to airports."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Gabarito.Hídrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Horizontais
        Niv4: Cota.Gabaritada
      Definição:
        pt: "Gabarito que define os níveis variáveis de um corpo de água natural, como o mar ou crescentes máximas e mínimas de rios e lagoas. Referência para projetos em zonas litorais ou alagáveis."
        es: "Plantilla que define los niveles variables de un cuerpo de agua natural, como el mar o los máximos y mínimos ascendentes de ríos y estanques. Referencia para proyectos en zonas costeras o inundables."
        en: "Template that defines the varying levels of a natural body of water, such as the sea or rising maximums and minimums of rivers and ponds. Reference for projects in coastal or floodable areas."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Gabarito.Municipal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Horizontais
        Niv4: Cota.Gabaritada
      Definição:
        pt: "Gabarito de altura máxima permitida para as edificações em cada área urbana. Estabelecido por leis municipais de uso e ocupação do solo. Não pode ser ultrapassado pelo projeto."
        es: "El medidor de altura máxima permitía edificios en cada área urbana. Establecido por las leyes municipales de uso y ocupación del suelo. No puede ser superado por el proyecto."
        en: "Maximum height gauge allowed for buildings in each urban area. Established by municipal laws of land use and occupation. It cannot be overtaken by the project."
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Fachada.Principal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.de.Elevações
        Niv4: Vista.do.Projeto
      Definição:
        pt: "Símbolo de Elevação da Fachada Principal. Relativa ao Norte do projeto de Revit. O marcador da vista poderá ser declarado com um tipo específco."
        es: "Símbolo de elevación de la fachada principal. En relación con el norte del proyecto Revit. El marcador de vista puede declararse con un tipo específico."
        en: "Symbol of Elevation of the Main Façade. Relative to the North of the Revit project. The view marker can be declared with a specific type."
      Elementos:
        categoria.revit: "[ OST_Elev : OST_ElevationMarks ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Fachada.Fundos
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.de.Elevações
        Niv4: Vista.do.Projeto
      Definição:
        pt: "Símbolo de Elevação da Fachada dos Fundos. Relativa à Fachada Principal ou Norte de Projeto Revit. O marcador da vista poderá ser declarado com um tipo específco."
        es: "Símbolo de la elevación de la fachada trasera. Relacionado con la fachada principal o norte del Proyecto Revit. El marcador de vista puede declararse con un tipo específico."
        en: "Symbol of Elevation of the Back Façade. Relating to the Main or North Façade of Revit Project. The view marker can be declared with a specific type."
      Elementos:
        categoria.revit: "[ OST_Elev : OST_ElevationMarks ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Fachada.Lateral.Derecha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.de.Elevações
        Niv4: Vista.do.Projeto
      Definição:
        pt: "Símbolo de Elevação da Fachada Lateral Direita. Relativa à Fachada Principal ou Norte de Projeto Revit. O marcador da vista poderá ser declarado com um tipo específco."
        es: "Símbolo de elevación de la fachada del lado derecho. Relacionado con la fachada principal o norte del Proyecto Revit. El marcador de vista puede declararse con un tipo específico."
        en: "Right Side Facade Elevation Symbol. Relating to the Main or North Façade of Revit Project. The view marker can be declared with a specific type."
      Elementos:
        categoria.revit: "[ OST_Elev : OST_ElevationMarks ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Fachada.Lateral.Esquerda
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.de.Elevações
        Niv4: Vista.do.Projeto
      Definição:
        pt: "Símbolo de Elevação da Fachada Lateral Esquerda. Relativa à Fachada Principal ou Norte de Projeto Revit. O marcador da vista poderá ser declarado com um tipo específco."
        es: "Símbolo de elevación de la fachada lateral izquierda. Relacionado con la fachada principal o norte del Proyecto Revit. El marcador de vista puede declararse con un tipo específico."
        en: "Symbol of Elevation of the Left Side Façade. Relating to the Main or North Façade of Revit Project. The view marker can be declared with a specific type."
      Elementos:
        categoria.revit: "[ OST_Elev : OST_ElevationMarks ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Fachada.Inespecífica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.de.Elevações
        Niv4: Vista.do.Projeto
      Definição:
        pt: "Símbolo de Elevação de uma Fachada Secundária. Relativa à Fachada Principal ou Norte de Projeto Revit. O marcador da vista poderá ser declarado com um tipo específco."
        es: "Símbolo de la elevación de una fachada secundaria. Relacionado con la fachada principal o norte del Proyecto Revit. El marcador de vista puede declararse con un tipo específico."
        en: "Symbol of Elevation of a Secondary Façade. Relating to the Main or North Façade of Revit Project. The view marker can be declared with a specific type."
      Elementos:
        categoria.revit: "[ OST_Elev : OST_ElevationMarks ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Vista.Interna
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.de.Elevações
        Niv4: Vista.do.Projeto
      Definição:
        pt: "Símbolo de Elevação de uma Vista Interna definida no projeto, para paginação de banheiros e cozinhas, por exemplo: o marcador da vista poderá ser declarado com um tipo específco."
        es: "Símbolo de elevación de una vista interior definido en el proyecto, para la paginación de baños y cocinas, por ejemplo: el marcador de vista puede declararse con un tipo específico."
        en: "Elevation Symbol of an Interior View defined in the project, for pagination of bathrooms and kitchens, for example: the view marker can be declared with a specific type."
      Elementos:
        categoria.revit: "[ OST_ElevationMarks ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Eixo.Estrutural
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Estruturantes
        Niv4: Eixo.de.Estrutura
      Definição:
        pt: "Eixos de projeto usados para localização dos pilares, simetrias, corpos, etc."
        es: "Ejes de diseño utilizados para la ubicación de columnas, simetrías, cuerpos, etc."
        en: "Design axes used for column location, symmetries, bodies, etc."
      Elementos:
        categoria.revit: "[ OST_Grids ]"
        classe.ifc: "[ IfcGrid ]"

    - Classe: Eixo.Estrutural.Irregular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Estruturantes
        Niv4: Eixo.de.Estrutura
      Definição:
        pt: "Eixos de projeto dispostos de modo irregular usados para localização dos pilares, simetrias, corpos, etc."
        es: "Ejes de diseño dispuestos de manera irregular usados para la ubicación de columnas, simetrías, cuerpos, etc."
        en: "Irregularly arranged design axes used for the location of columns, symmetries, bodies, etc."
      Elementos:
        categoria.revit: "[ OST_Grids ]"
        classe.ifc: "[ IfcGridIRREGULAR ]"

    - Classe: Eixo.Estrutural.Radial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Estruturantes
        Niv4: Eixo.de.Estrutura
      Definição:
        pt: "Eixos de projeto dispostos radialmente usados para localização dos pilares, simetrias, corpos, etc."
        es: "Ejes de diseño dispuestos radialmente usados para la ubicación de columnas, simetrías, cuerpos, etc."
        en: "Radially arranged design axes used for location of columns, symmetries, bodies, etc."
      Elementos:
        categoria.revit: "[ OST_Grids ]"
        classe.ifc: "[ IfcGridRADIAL ]"

    - Classe: Eixo.Estrutural.Retangular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Estruturantes
        Niv4: Eixo.de.Estrutura
      Definição:
        pt: "Eixos de projeto dispostos de modo matricial regular usados para localização dos pilares, simetrias, corpos, etc."
        es: "Ejes de diseño dispuestos regularmente usados para la ubicación de columnas, simetrías, cuerpos, etc."
        en: "Regularly arranged design axes used for column location, symmetries, bodies, etc."
      Elementos:
        categoria.revit: "[ OST_Grids ]"
        classe.ifc: "[ IfcGridRECTANGULAR ]"

    - Classe: Eixo.Estrutural.Triangular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Estruturantes
        Niv4: Eixo.de.Estrutura
      Definição:
        pt: "Eixos de projeto dispostos de modo inclinado ou triangular usados para localização dos pilares, simetrias, corpos, etc."
        es: "Ejes de diseño dispuestos de forma inclinada o triangular usados para localizar columnas, simetrías, cuerpos, etc."
        en: "Design axes arranged in an inclined or triangular manner used to locate columns, symmetries, bodies, etc."
      Elementos:
        categoria.revit: "[ OST_Grids ]"
        classe.ifc: "[ IfcGridTRIANGULAR ]"

    - Classe: Símbolo.de.Eixo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Estruturantes
        Niv4: Eixo.de.Estrutura
      Definição:
        pt: "Elemento simbólico de referência da posição do Eixo Estrutural: marcador de Eixo."
        es: "Elemento simbólico de referencia de la posición del eje estructural: marcador del eje."
        en: "Symbolic reference element of the position of the Structural Axis: Axis marker."
      Elementos:
        categoria.revit: "[ OST_Grids ]"
        classe.ifc: "[ IfcGridTRIANGULAR ]"

    - Classe: Eixo.Simetria.Principal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Estruturantes
        Niv4: Eixo.de.Simetria
      Definição:
        pt: "Elemento simbólico de referência da posição de um Eixo de Simetria Axial Principal do Edifício."
        es: "Elemento simbólico de referencia de la posición de un eje axial principal de simetría del edificio."
        en: "Symbolic reference element of the position of a Main Axial Symmetry Axis of the Building."
      Elementos:
        categoria.revit: "[ OST_Grids ]"
        classe.ifc: "[ IfcGrid ]"

    - Classe: Eixo.Simetria.Local
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Estruturantes
        Niv4: Eixo.de.Simetria
      Definição:
        pt: "Elemento simbólico de referência da posição de um Eixo de Simetria Axial Secundário ou Local de uma Parte do Edifício."
        es: "Elemento de referencia simbólico de la posición de un eje axial secundario o local de simetría de una parte del edificio."
        en: "Symbolic reference element of the position of a Secondary or Local Axial Symmetry Axis of a Part of the Building."
      Elementos:
        categoria.revit: "[ OST_Grids ]"
        classe.ifc: "[ IfcGrid ]"

    - Classe: Campus
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.de.Implantação
        Niv4: Divisas.e.Entorno
      Definição:
        pt: "Se refere ao local de implantação tipo Campus onde se encontra o projeto. Usada para projetos urbanos implantados em Lotes grandes tipo Campus."
        es: "Se refiere al lugar de implementación tipo campus donde se encuentra el proyecto. Se utiliza para proyectos urbanos implementados en grandes parcelas tipo campus."
        en: "It refers to the Campus-type implementation location where the project is located. Used for urban projects implemented in large Campus type Lots."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcSpaceGFA ]"
      Códigos:
        código.abnt: "[ 4A.01.13.07 ]"

    - Classe: Lote.Urbano
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.de.Implantação
        Niv4: Divisas.e.Entorno
      Definição:
        pt: "Se refere ao local de implantação tipo Lote urbano onde se encontra o projeto. Usada para projetos urbanos implantados em lotes normais."
        es: "Se refiere al lugar de implementación tipo parcela urbana donde se encuentra el proyecto. Se usa para proyectos urbanos implantados en parcelas normales."
        en: "It refers to the place of implementation type Urban lot where the project is located. Used for urban projects implanted on normal lots."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcSpaceGFA ]"
      Códigos:
        código.abnt: "[ 4A.01 ]"

    - Classe: Área.Bruta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.de.Implantação
        Niv4: Divisas.e.Entorno
      Definição:
        pt: "Delimitação de espaço de Área Bruta do Projeto implantado."
        es: "Se implementó la delimitación del área bruta del proyecto."
        en: "Delimitation of the Gross Area of the Project implemented."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcSpaceGFA ]"
      Códigos:
        código.abnt: "[ 4A.01.01.10 ]"

    - Classe: Área.Edificável
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.de.Implantação
        Niv4: Divisas.e.Entorno
      Definição:
        pt: "Delimitação de espaço construível para implantar o projeto."
        es: "Delimitación del espacio construible para llevar a cabo el proyecto."
        en: "Delimitation of buildable space to implement the project."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcExternalSpatialElementEXTERNAL ]"
      Códigos:
        código.abnt: "[ 4A.01.01.10 ]"

    - Classe: Recuo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.de.Implantação
        Niv4: Divisas.e.Entorno
      Definição:
        pt: "Delimitação de espaço de Recuo Frontal do Lote."
        es: "Delimitación del retroceso frontal del terreno."
        en: "Delimitation of the Frontal Setback of the Lot."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcSpaceGFA ]"
      Códigos:
        código.abnt: "[ 4A.01.01.16 ]"

    - Classe: Afastamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.de.Implantação
        Niv4: Divisas.e.Entorno
      Definição:
        pt: "Delimitação de espaço de Afastamentos do Lote."
        es: "Delimitación del espacio de despejamiento de lotes."
        en: "Delimitation of the space of Lot Clearances."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcSpaceGFA ]"
      Códigos:
        código.abnt: "[ 4A.01.01.19 ]"

    - Classe: Construção.Vizinha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.de.Implantação
        Niv4: Divisas.e.Entorno
      Definição:
        pt: "Espaço ocupado por construções vizinhas ao local de implantação."
        es: "Espacio ocupado por edificios vecinos al lugar de implantación."
        en: "Space occupied by buildings neighboring the site of implantation."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcExternalSpatialElementEXTERNAL_FIRE ]"
      Códigos:
        código.abnt: "[ 4A.01.13.04 ]"

    - Classe: Áreas.Exteriores
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.de.Implantação
        Niv4: Divisas.e.Entorno
      Definição:
        pt: "Espaço exterior de um projeto implantado."
        es: "Espacio exterior de un proyecto implantado."
        en: "Outdoor space of an implanted project."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcSpaceEXTERNAL ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Áreas.Exteriores.Hídricas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.de.Implantação
        Niv4: Divisas.e.Entorno
      Definição:
        pt: "Espaço exterior coberto com água ao redor do edifício implantado."
        es: "Espacio exterior cubierto de agua alrededor del edificio implantado."
        en: "Outdoor space covered with water around the implanted building."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcExternalSpatialElementEXTERNAL_WATER ]"
      Códigos:
        código.abnt: "[ 4A.04.07 ]"

    - Classe: Áreas.Exteriores.Arvorizadas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.de.Implantação
        Niv4: Divisas.e.Entorno
      Definição:
        pt: "Espaço exterior arvorizado de um projeto implantado."
        es: "Árbol espacial exterior de un proyecto implantado."
        en: "Outdoor space tree of an implanted project."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcSpaceEXTERNAL ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Áreas.de.Preservação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.de.Implantação
        Niv4: Divisas.e.Entorno
      Definição:
        pt: "Espaço exterior protegido por algum tipo de disposição de preservação ambiental."
        es: "Espacio exterior protegido por algún tipo de protección medioambiental."
        en: "Outdoor space protected by some kind of environmental preservation provision."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcSpaceEXTERNAL ]"
      Códigos:
        código.abnt: "[ 4A.01.07 ]"

    - Classe: Doca
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.de.Implantação
        Niv4: Divisas.e.Entorno
      Definição:
        pt: "Espaços arquitetônicos exteriores dedicados para Carga e Descarga tipo Doca."
        es: "Espacios arquitectónicos exteriores dedicados para carga y descarga tipo muelle."
        en: "Dedicated outdoor architectural spaces for Dock-type Loading and Unloading."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcSpacePARKING ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Pátio.Logístico 
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.de.Implantação
        Niv4: Divisas.e.Entorno
      Definição:
        pt: "Espaços arquitetônicos exteriores dedicados para Armazenamento temporário de produtos tipo pátio."
        es: "Espacios arquitectónicos exteriores dedicados para el almacenamiento temporal de productos tipo patio."
        en: "Dedicated outdoor architectural spaces for temporary storage of patio-type products."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcSpacePARKING ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Estacionamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.de.Implantação
        Niv4: Divisas.e.Entorno
      Definição:
        pt: "Espaços arquitetônicos exteriores dedicados para usar como vaga de estacionamento de veículos, incluindo acesso."
        es: "Espacios arquitectónicos exteriores dedicados para usar como aparcamiento de vehículos, incluyendo acceso."
        en: "Dedicated exterior architectural spaces to use as vehicle parking space, including access."
      Elementos:
        categoria.revit: "[ OST_Areas ]"
        classe.ifc: "[ IfcSpacePARKING ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Gerais
      Definição:
        pt: "Espaços arquitetônicos que ainda não tem sido especificados com uma funcionalidade definida ou que ainda não tem uma classe definida nesta Ontologia."
        es: "Espacios arquitectónicos que aún no han sido especificados con una funcionalidad definida o que aún no tienen una clase definida en esta Ontología."
        en: "Architectural spaces that have not yet been specified with a defined functionality or that do not yet have a defined class in this Ontology."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Articulador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Gerais
      Definição:
        pt: "Espaços arquitetônicos que têm função de articular outros ambientes e areas de um projeto: Podem ser Circulações, Halls, Escadas, Elevadores, Foyers, Saídas de Emergência, etc... "
        es: "Espacios arquitectónicos que tienen la función de articular otros entornos y áreas de un proyecto: pueden ser circulaciones, vestíbulos, escaleras, ascensores, vestíbulos, salidas de emergencia, etc..."
        en: "Architectural spaces that have the function of articulating other environments and areas of a project: They can be Circulations, Halls, Stairs, Elevators, Foyers, Emergency Exits, etc..."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Shaft
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Gerais
      Definição:
        pt: "Espaços arquitetônicos que têm função de passagem vertical para sistemas prediais de tubulações e dutos. "
        es: "Espacios arquitectónicos que tienen una función de paso vertical para construir sistemas de tuberías y conductos."
        en: "Architectural spaces that have a vertical passage function for building systems of pipes and ducts."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.13.01 ]"

    - Classe: Ambiente.Acústico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Específicos
      Definição:
        pt: "Espaços arquitetônicos com tratamento acústico especializado como estúdios de gravação, radio e TV, etc."
        es: "Espacios arquitectónicos con tratamiento acústico especializado como estudios de grabación, radio y televisión, etc."
        en: "Architectural spaces with specialized acoustic treatment such as recording studios, radio and TV, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Anecóico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Específicos
      Definição:
        pt: "Espaços arquitetônicos com tratamento acústico especializado para eliminar as reflexões sonoras (eco)."
        es: "Espacios arquitectónicos con tratamiento acústico especializado para eliminar reflejos sonoros (eco)."
        en: "Architectural spaces with specialized acoustic treatment to eliminate sound reflections (echo)."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Reverberante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Específicos
      Definição:
        pt: "Espaços arquitetônicos com tratamento acústico especializado para aumentar o tempo de reflexão sonoras."
        es: "Espacios arquitectónicos con tratamiento acústico especializado para aumentar el tiempo de reflexión del sonido."
        en: "Architectural spaces with specialized acoustic treatment to increase sound reflection time."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Grande
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Específicos
      Definição:
        pt: "Espaços arquitetônicos dimensionados como grandes ambientes estruturantes de um projeto, como plateias de cinema, teatro, etc."
        es: "Espacios arquitectónicos dimensionados como grandes entornos estructurados de un proyecto, como audiencias de cine, teatro, etc."
        en: "Architectural spaces sized as large structuring environments of a project, such as cinema audiences, theater, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Expositivo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Específicos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para expor obras de arte ou produtos, para museus, exposições, etc."
        es: "Espacios arquitectónicos dimensionados y equipados para exhibir obras de arte o productos, para museos, exposiciones, etc."
        en: "Architectural spaces sized and equipped to exhibit works of art or products, for museums, exhibitions, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Teca
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Específicos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para guardar produtos culturais como bibliotecas, hemerotecas, mapotecas, discotecas, midiatecas, etc."
        es: "Espacios arquitectónicos dimensionados y equipados para almacenar productos culturales como bibliotecas, bibliotecas de periódicos, bibliotecas de mapas, discotecas, bibliotecas de medios, etc."
        en: "Architectural spaces sized and equipped to store cultural products such as libraries, newspaper libraries, map libraries, discotheques, media libraries, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Frio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Específicos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para guardar produtos em baixas temperaturas, como Espaços arquitetônicos de frezzers, Espaços arquitetônicos refrigeradas, etc."
        es: "Espacios arquitectónicos de tamaño y equipamiento para almacenar productos a bajas temperaturas, como espacios arquitectónicos Frezzers, espacios arquitectónicos refrigerados, etc."
        en: "Architectural spaces sized and equipped to store products at low temperatures, such as Frezzers Architectural Spaces, Refrigerated Architectural Spaces, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Telemático
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Específicos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para servidores informáticos de atividades virtuais telemáticas."
        es: "Espacios arquitectónicos dimensionados y equipados para servidores informáticos para actividades telemáticas virtuales."
        en: "Architectural spaces sized and equipped for computer servers for virtual telematic activities."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Gastronômico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Específicos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividades de alimentação de atendimento ao público como restaurantes, bares, quiosque, etc."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades de servicio público en la gastronomía como restaurantes, bares, quioscos, etc."
        en: "Architectural spaces sized and equipped for public service food activities such as restaurants, bars, kiosks, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Manutenção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Específicos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividades de Limpeza e Manutenção predial, etc."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades de limpieza y mantenimiento de edificios, etc."
        en: "Architectural spaces sized and equipped for Cleaning and Building Maintenance activities, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Logístico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Específicos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para Recepção, Guarda e Distribuição de elementos tipo depósito logístico."
        es: "Espacios arquitectónicos diseñados y equipados para la recepción, almacenamiento y distribución de elementos logísticos tipo almacén."
        en: "Architectural spaces designed and equipped for the reception, storage and distribution of logistic warehouse-type elements."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Blindado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Específicos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividades que devam permanecer blindadas pelo uso de explosivos ou emissores de radiação."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades que deben permanecer protegidos por el uso de explosivos o emisores de radiación."
        en: "Architectural spaces sized and equipped for activities that must remain shielded by the use of explosives or radiation emitters."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Tério
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Específicos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividades referentes a manipulação animal como biotérios ou espaços de sepultamento como cemitério ou necrotérios. "
        es: "Espacios arquitectónicos de tamaño y equipamiento para actividades relacionadas con la manipulación animal, como vivarios, o espacios funerarios como cementerios o morgues."
        en: "Architectural spaces sized and equipped for activities related to animal manipulation such as vivariums or burial spaces such as cemetery or morgues."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Quarentena
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Específicos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividades que precisem espaços de quarentena ou controles temporários."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades que requieren espacios de cuarentena o controles temporales."
        en: "Architectural spaces sized and equipped for activities that require quarantine spaces or temporary controls."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Tribunal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Específicos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividades ou processos relativos a atos judiciais."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades o procesos relacionados con actos judiciales."
        en: "Architectural spaces sized and equipped for activities or processes related to judicial acts."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Estacionamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Específicos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividades de ingresso, estadia e egresso de veículos."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades de entrada, estancia y salida de vehículos."
        en: "Architectural spaces sized and equipped for vehicle entry, stay and exit activities."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Esportivo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Esportivos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividades esportivas, etc."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades deportivas, etc."
        en: "Architectural spaces sized and equipped for sports activities, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Quadra.Esportiva
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Esportivos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividades esportivas ao ar livre ou coberta tipo Quadra de esporte."
        es: "Espacios arquitectónicos diseñados y equipados para actividades deportivas al aire libre o interior, como pistas deportivas."
        en: "Architectural spaces designed and equipped for outdoor or indoor sports activities such as sports courts."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Piscina.Esportiva
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Esportivos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividades esportivas aquáticas ao ar livre ou coberta tipo Piscina de esporte."
        es: "Espacios arquitectónicos diseñados y equipados para actividades acuáticas al aire libre o interior, como piscinas deportivas."
        en: "Architectural spaces designed and equipped for outdoor or indoor water sports activities such as sports pools."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Pista.Esportiva
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Esportivos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividades esportivas de corridas em pistas de esporte."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades deportivas de competición en pistas deportivas."
        en: "Architectural spaces sized and equipped for sports activities of racing on sports tracks."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Arquibancada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Esportivos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para o público ver um evento esportivo tipo Arquibancada."
        es: "Espacios arquitectónicos dimensionados y equipados para que el público pueda ver un evento deportivo como Grandstand."
        en: "Architectural spaces sized and equipped for the public to see a sporting event like Grandstand."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Vestiário.Esportivo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Esportivos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para Vestiário esportivo."
        es: "Espacios arquitectónicos de tamaño y equipamiento para vestuarios deportivos."
        en: "Architectural spaces sized and equipped for sports locker room."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Sanitário.Masculino
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Sanitários.Coletivos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados com peças sanitárias para uso masculino."
        es: "Espacios arquitectónicos dimensionados y equipados con partes sanitarias para uso masculino."
        en: "Architectural spaces sized and equipped with sanitary parts for male use."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.13.13 ]"

    - Classe: Sanitário.Feminino
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Sanitários.Coletivos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados com peças sanitárias para uso masculino."
        es: "Espacios arquitectónicos dimensionados y equipados con partes sanitarias para uso masculino."
        en: "Architectural spaces sized and equipped with sanitary parts for male use."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.13.13 ]"

    - Classe: Sanitário.Indiferenciado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Sanitários.Coletivos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados com peças sanitárias para uso comum feminino e masculino."
        es: "Espacios arquitectónicos dimensionados y equipados con componentes sanitarios para uso común tanto por mujeres como por hombres."
        en: "Architectural spaces sized and equipped with sanitary parts for common use by women and men."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.13.13 ]"

    - Classe: Sanitário.PNE
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Sanitários.Coletivos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados com peças sanitárias para uso por pessoas com necessidades especiais (PNE)."
        es: "Espacios arquitectónicos dimensionados y equipados con componentes sanitarios para uso de personas con necesidades especiales (PNE)."
        en: "Architectural spaces sized and equipped with sanitary parts for use by people with special needs (PNE)."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.13.13 ]"

    - Classe: Sanitário.WC
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Sanitários.Coletivos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados com peças sanitárias de um banheiro pequenho."
        es: "Espacios arquitectónicos de tamaño y equipamiento con partes sanitarias de un pequeño baño."
        en: "Architectural spaces sized and equipped with sanitary parts of a small bathroom."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.13.13 ]"

    - Classe: Ambiente.Trabalho
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Comerciais
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para trabalho comercial administrativo."
        es: "Espacios arquitectónicos dimensionados y equipados para trabajos comerciales administrativos."
        en: "Architectural spaces sized and equipped for administrative commercial work."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Trocas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Comerciais
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividades comerciais como compra, venda ou trocas de produtos com participação de público. Podem ser bilheterias ou espaços de atendimento."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades comerciales como la compra, venta o intercambio de productos con participación pública. Pueden ser taquillas o espacios de servicio."
        en: "Architectural spaces sized and equipped for commercial activities such as buying, selling or exchanging products with public participation. They can be ticket offices or service spaces."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Social
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Habitacionais
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para função residencial de Estar - Espaços arquitetônicos, Varandas, etc."
        es: "Espacios arquitectónicos dimensionados y equipados para la función residencial de la vivienda: espacios arquitectónicos, balcones, etc."
        en: "Architectural spaces sized and equipped for residential function of Living - Architectural spaces, Balconies, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Intimo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Habitacionais
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para função residencial íntima - Quartos, Vestidores, etc."
        es: "Espacios arquitectónicos dimensionados y equipados para funciones residenciales íntimas: dormitorios, vestidores, etc."
        en: "Architectural spaces sized and equipped for intimate residential function - Bedrooms, Dressing rooms, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Higiene
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Habitacionais
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para função residencial de higiene - Banheiros, WC, etc."
        es: "Espacios arquitectónicos dimensionados y equipados para la higiene residencial - baños, aseos, etc."
        en: "Architectural spaces sized and equipped for residential hygiene function - Bathrooms, toilets, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Serviço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Habitacionais
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para função residencial de serviço - Areas, Cozinhas, etc."
        es: "Espacios arquitectónicos dimensionados y equipados para funciones de servicio residencial: áreas, cocinas, etc."
        en: "Architectural spaces sized and equipped for residential service function - Areas, Kitchens, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Lazer 
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Habitacionais
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para função residencial de Lazer como Espaços arquitetônicos de TV, jogos, etc."
        es: "Espacios arquitectónicos de tamaño y equipamiento para funciones residenciales de ocio, como espacios arquitectónicos para televisión, juegos, etc."
        en: "Architectural spaces sized and equipped for residential leisure function such as architectural spaces for TV, games, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Profissional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Habitacionais
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para função residencial de atividades profissionais."
        es: "Espacios arquitectónicos dimensionados y equipados para la función residencial de actividades profesionales."
        en: "Architectural spaces sized and equipped for residential function of professional activities."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Saúde
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.de.Saúde
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividade hospitalar de atividades gerais de assistência à saúde."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades hospitalarias o de atención sanitaria general."
        en: "Architectural spaces sized and equipped for hospital activity of general health care activities."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Ambiente.Análises
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.de.Saúde
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividade hospitalar para realizar atividade de Análise Clínica."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades hospitalarias para llevar a cabo actividades de Análisis Clínico."
        en: "Architectural spaces sized and equipped for hospital activity to carry out Clinical Analysis activity."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Ambiente.Quirúrgico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.de.Saúde
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividade hospitalar para realizar atividade Quirúrgica."
        es: "Espacios arquitectónicos dimensionados y equipados para la actividad hospitalaria que lleve a cabo actividades quirúrgicas."
        en: "Architectural spaces sized and equipped for hospital activity to carry out surgical activity."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Ambiente.Internação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.de.Saúde
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividade hospitalar para realizar processo de Internação."
        es: "Espacios arquitectónicos dimensionados y equipados para la actividad hospitalaria que lleve a cabo el proceso de hospitalización."
        en: "Architectural spaces sized and equipped for hospital activity to carry out the Inpatient process."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Ambiente.UTI
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.de.Saúde
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividade hospitalar para realizar processo de Internação de Cuidados Intensivos."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades hospitalarias que lleven a cabo el proceso de hospitalización en cuidados intensivos."
        en: "Architectural spaces sized and equipped for hospital activity to carry out the Intensive Care Hospitalization process."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Ambiente.Imagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.de.Saúde
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividade hospitalar para realizar Diagnóstico por Imagens (Tomografias, Ressonâncias, Ecografias, etc.)"
        es: "Espacios arquitectónicos dimensionados y equipados para actividades hospitalarias para realizar imágenes diagnósticas (TAC, resonancias magnéticas, ecografías, etc.)"
        en: "Architectural spaces sized and equipped for hospital activity to perform Diagnostic Imaging (CT scans, MRIs, Ultrasounds, etc.)"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Ambiente.Terapia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.de.Saúde
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividade hospitalar para realizar Terapias com pacientes (Fisioterapias, respiratórias, etc)."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades hospitalarias para realizar terapias con pacientes (fisioterapia, respiratorios, etc.)."
        en: "Architectural spaces sized and equipped for hospital activity to carry out therapies with patients (physiotherapy, respiratory, etc.)."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Ambiente.Hidroterapia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.de.Saúde
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividade hospitalar para realizar atividades Terapéuticas em Piscina, etc."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades hospitalarias para realizar actividades terapéuticas en piscinas, etc."
        en: "Architectural spaces sized and equipped for hospital activity to carry out Therapeutic activities in Swimming Pool, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Ambiente.Emergência
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.de.Saúde
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividade hospitalar para realizar Atendimento de Emergências."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades hospitalarias para realizar atención de urgencias."
        en: "Architectural spaces sized and equipped for hospital activity to perform Emergency Care."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Ambiente.Triagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.de.Saúde
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividade hospitalar para realizar Triagem de Pacientes ou Materiais."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades hospitalarias para realizar cribado de pacientes o materiales."
        en: "Architectural spaces sized and equipped for hospital activity to perform Patient or Material Screening."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Ambiente.Veicular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.de.Saúde
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividade hospitalar para realizar movimentação Veicular."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades hospitalarias que permitan el movimiento vehicular."
        en: "Architectural spaces sized and equipped for hospital activity to carry out vehicular movement."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Ambiente.Espera
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.de.Saúde
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividade hospitalar para realizar atividades de Espera."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades hospitalarias que lleven a cabo actividades de espera."
        en: "Architectural spaces sized and equipped for hospital activity to carry out Waiting activities."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Ambiente.Consultório
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.de.Saúde
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividade hospitalar para realizar atividades de Consulta Médica."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades hospitalarias que lleven a cabo actividades de Consulta Médica."
        en: "Architectural spaces sized and equipped for hospital activity to carry out Medical Consultation activities."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Ambiente.Enfermagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.de.Saúde
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividade hospitalar para realizar atividades de Enfermagem."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades hospitalarias para llevar a cabo actividades de enfermería."
        en: "Architectural spaces sized and equipped for hospital activity to carry out Nursing activities."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Ambiente.Biossegurança.NB1
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.de.Risco
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividade de Laboratório de Risco Biológico Baixo. Práticas básicas de microbiologia. Sem barreiras especiais."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades de Laboratorio de Bajo Riesgo Biológico. Prácticas básicas de microbiología. Sin barreras especiales."
        en: "Architectural spaces sized and equipped for Low Biological Risk Laboratory activity. Basic microbiology practices. No special barriers."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.37.61 ]"

    - Classe: Ambiente.Biossegurança.NB2
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.de.Risco
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividade de Laboratório de Risco Biológico Moderado. Com barreiras primárias (EPIs, pia, descontaminação). Acesso restrito."
        es: "Espacios arquitectónicos dimensionados y equipados para la actividad del Laboratorio de Riesgo Biológico Moderado. Con barreras primarias (EPI, sustrador, descontaminación). Acceso restringido."
        en: "Architectural spaces sized and equipped for the activity of Moderate Biological Risk Laboratory. With primary barriers (PPE, sink, decontamination). Restricted access."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.37.61 ]"

    - Classe: Ambiente.Biossegurança.NB3
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.de.Risco
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividade de Laboratório de Risco Biológico Alto. Com contenção avançada (cabines de segurança, ventilação controlada, chuveiros de água). Acesso rigoroso."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades de Laboratorio de Alto Riesgo Biológico. Con contención avanzada (cabinas de seguridad, ventilación controlada, duchas con agua). Acceso estricto."
        en: "Architectural spaces sized and equipped for High Biological Risk Laboratory activity. With advanced containment (safety cabins, controlled ventilation, water showers). Strict access."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.37.61 : 4A.43.55.16 ]"

    - Classe: Ambiente.Biossegurança.NB4
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.de.Risco
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividade de Laboratório de Risco Biológico Muito Alto. Com máxima contenção (macacões com ar filtrado, chuveiro químico, zonas isoladas)."
        es: "Espacios arquitectónicos dimensionados y equipados para la actividad del Laboratorio de Muy Alto Riesgo Biológico. Con máxima contención (monos con aire filtrado, ducha química, zonas aisladas)."
        en: "Architectural spaces sized and equipped for the activity of Very High Biological Risk Laboratory. With maximum containment (overalls with filtered air, chemical shower, isolated areas)."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.37.61 ]"

    - Classe: Ambiente.Paramentação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.de.Risco
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividade de Paramentação de profissional que trabalha em ambiente de contenção de Biossegurança."
        es: "Espacios arquitectónicos dimensionados y equipados para la actividad de vestimiento de profesionales que trabajan en un entorno de contención de bioseguridad."
        en: "Architectural spaces sized and equipped for the activity of Vestment of professionals who work in a Biosafety containment environment."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.37.61 ]"

    - Classe: Ambiente.Infantil
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Formativos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividades infantis."
        es: "Espacios arquitectónicos de tamaño y equipamiento para actividades infantiles."
        en: "Architectural spaces sized and equipped for children's activities."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Ensino
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Formativos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividades de Ensino e Pesquisa geral"
        es: "Espacios arquitectónicos dimensionados y equipados para actividades docentes e investigadoras generales"
        en: "Architectural spaces sized and equipped for Teaching and General Research activities"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Ensino.Artístico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Formativos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividades de Ensino e Pesquisa Artística relacionadas à plástica, como pintura, escultura, etc."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades de enseñanza e investigación artística relacionadas con los plásticos, como pintura, escultura, etc."
        en: "Architectural spaces sized and equipped for Teaching and Artistic Research activities related to plastics, such as painting, sculpture, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Ensino.Científico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Formativos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividades de Ensino e Pesquisa de Ciências."
        es: "Espacios arquitectónicos dimensionados y equipados para actividades de enseñanza e investigación científica."
        en: "Architectural spaces sized and equipped for Science Teaching and Research activities."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Ensino.Técnico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Formativos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para Ensino ou Pesquisa em habilidades técnicas, gráficas, eletrônicas, etc."
        es: "Espacios arquitectónicos dimensionados y equipados para la enseñanza o la investigación en habilidades técnicas, gráficas, electrónicas, etc."
        en: "Architectural spaces sized and equipped for Teaching or Research in technical, graphic, electronic skills, etc."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Ensino.Informática
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Formativos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para Ensino ou Pesquisa em Informática."
        es: "Espacios arquitectónicos dimensionados y equipados para la enseñanza o la investigación en informática."
        en: "Architectural spaces sized and equipped for Teaching or Research in Informatics."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Ensino.Química
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Formativos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para Ensino ou Pesquisa em Química."
        es: "Espacios arquitectónicos dimensionados y equipados para la enseñanza o investigación en química."
        en: "Architectural spaces sized and equipped for Teaching or Research in Chemistry."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Ensino.Física
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Formativos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para Ensino ou Pesquisa em Física."
        es: "Espacios arquitectónicos dimensionados y equipados para la enseñanza o investigación en física."
        en: "Architectural spaces sized and equipped for Teaching or Research in Physics."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Ensino.Biologia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Formativos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para Ensino ou Pesquisa em Biologia."
        es: "Espacios arquitectónicos dimensionados y equipados para la enseñanza o investigación en Biología."
        en: "Architectural spaces sized and equipped for Teaching or Research in Biology."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Ensino.Música
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Formativos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para Ensino ou Pesquisa em Música ou Artes Performáticas."
        es: "Espacios arquitectónicos dimensionados y equipados para la enseñanza o investigación en música o artes escénicas."
        en: "Architectural spaces sized and equipped for Teaching or Research in Music or Performing Arts."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Ensino.FabLab
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Formativos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para Ensino ou Pesquisa em fabricação robótica, impressão 3D, corte a laser e outras tecnologias de fabricação."
        es: "Espacios arquitectónicos dimensionados y equipados para la enseñanza o la investigación en fabricación robótica, impresión 3D, corte láser y otras tecnologías de fabricación."
        en: "Architectural spaces sized and equipped for Teaching or Research in robotic fabrication, 3D printing, laser cutting and other fabrication technologies."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Ambiente.Recreativo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Formativos
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para atividades escolares recreativas."
        es: "Espacios arquitectónicos de tamaño y equipamiento para actividades escolares recreativas."
        en: "Architectural spaces sized and equipped for recreational school activities."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Camarim
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Culturais
      Definição:
        pt: "Espaços arquitetônicos dimensionados e equipados para a preparação de artistas."
        es: "Espacios arquitectónicos dimensionados y equipados para la preparación de artistas."
        en: "Architectural spaces sized and equipped for the preparation of artists."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Proscênio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Culturais
      Definição:
        pt: "Espaço frontal do palco, próximo à plateia. Integra arquitetonicamente à cena cumprindo funções estéticas e acústicas, chamada também de boca de cena."
        es: "Espacio frontal del escenario, cerca del público. Se integra arquitectónicamente en la escena, cumpliendo funciones estéticas y acústicas, también llamadas boca del escenario."
        en: "Front space of the stage, close to the audience. It integrates architecturally into the scene, fulfilling aesthetic and acoustic functions, also called the stage mouth."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Palco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Culturais
      Definição:
        pt: "Espaço exposto aos espectadores, onde os atores se apresentam. Pode ser elevado, plano, giratório, italiano, arena, entre outros formatos."
        es: "Espacio expuesto a los espectadores, donde actúan los actores. Puede ser elevado, plano, giratorio, italiano, arena, entre otros formatos."
        en: "Space exposed to spectators, where the actors perform. It can be elevated, flat, swivel, Italian, arena, among other formats."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Fundo.do.Palco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Culturais
      Definição:
        pt: "Espaço oculto e posterior ao palco, atrás da área de atuação dos artistas. Pode abrigar diversos elementos cenográficos, técnicos e funcionais à peça."
        es: "Espacio oculto y de vuelta al escenario, detrás de la zona de actuación de artistas. Puede albergar varios elementos escenográficos, técnicos y funcionales de la pieza."
        en: "Hidden space and back to the stage, behind the artists' performance area. It can house several scenographic, technical and functional elements to the piece."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Coxia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Culturais
      Definição:
        pt: "Espaço lateral ao palco, usado para a entrada e saída dos artistas."
        es: "Espacio lateral al escenario, utilizado para la entrada y salida de los artistas."
        en: "Space lateral to the stage, used for the entry and exit of the artists."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Foso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Culturais
      Definição:
        pt: "Espaço entre a plateia e o palco, normalmente abaixo do palco, para acomodar a orquestra durante um espetáculo musical ou de dança."
        es: "Espacio entre el público y el escenario, normalmente bajo el escenario, para acomodar a la orquesta durante una actuación musical o de danza."
        en: "Space between the audience and the stage, usually below the stage, to accommodate the orchestra during a musical or dance performance."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Plateia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Culturais
      Definição:
        pt: "Espaço no nível do palco, onde o público se acomoda com visão frontal ao palco."
        es: "Espacio a nivel del escenario, donde el público se sienta con vistas a la parte delantera del escenario."
        en: "Space at stage level, where the audience sits with a view of the front of the stage."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Balção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Culturais
      Definição:
        pt: "Espaço integrado à plateia, mas em nível superior onde o público se acomoda com visão frontal do palco."
        es: "El espacio está integrado al público, pero en un nivel superior donde el público puede acomodarse con una vista frontal del escenario."
        en: "Space integrated to the audience, but at an upper level where the audience is accommodated with a frontal view of the stage."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Camarote
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Culturais
      Definição:
        pt: "Espaço integrado à sala de espetáculo, geralmente reservado e com melhor visibilidade e conforto."
        es: "El espacio integrado en la sala de conciertos, normalmente reservado y con mejor visibilidad y comodidad."
        en: "Space integrated into the concert hall, usually reserved and with better visibility and comfort."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Galeria
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Culturais
      Definição:
        pt: "Espaço superior para acomodar o público com preços mais acessíveis."
        es: "Espacio superior para acomodar al público con precios más asequibles."
        en: "Superior space to accommodate the public with more affordable prices."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Nave.Industrial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Industriais
      Definição:
        pt: "Espaço Industrial tipo Grande Nave Industrial."
        es: "Tipo Espacio Industrial Edificio Industrial Grande."
        en: "Industrial Space type Large Industrial Building."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Galpão.Industrial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Industriais
      Definição:
        pt: "Espaço Industrial tipo Galpão."
        es: "Cobertizo tipo Espacio Industrial."
        en: "Industrial Space type Shed."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Siderúrgico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Industriais
      Definição:
        pt: "Espaço Industrial dimensionado e equipado com fornos ou equipamentos pesados para processamento de metais e ligas."
        es: "Espacio industrial de tamaño y equipado con hornos o maquinaria pesada para el procesamiento de metales y aleaciones."
        en: "Industrial space sized and equipped with furnaces or heavy equipment for processing metals and alloys."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Manufatura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Industriais
      Definição:
        pt: "Espaço Industrial dimensionado e equipado como uma Linha de Produção de bens em larga escala (automóveis, eletrônicos, têxteis e alimentos, etc.). É uma linha de montagem de máquinas automatizadas"
        es: "Espacio industrial dimensionado y equipado como línea de producción para bienes a gran escala (automóviles, electrónica, textiles y alimentos, etc.). Es una línea de montaje de máquinas automatizadas"
        en: "Industrial space sized and equipped as a Production Line for large-scale goods (automobiles, electronics, textiles and food, etc.). It is an assembly line of automated machines"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Oficina
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Industriais
      Definição:
        pt: "Espaço Industrial dimensionado e equipado como uma Oficina de Produção de bens em media ou baixa escala (móveis, equipamentos, pequenos veículos etc.). É preparado para montagens."
        es: "Espacio industrial de tamaño y equipamiento como taller de producción para mercancías de tamaño medio o bajo (muebles, equipos, vehículos pequeños, etc.). Se prepara para las asambleas."
        en: "Industrial Space sized and equipped as a Production Workshop for medium or low scale goods (furniture, equipment, small vehicles, etc.). It is prepared for assemblies."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Oficina.de.Pintura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Espaciais
        Niv4: Ambientes.Industriais
      Definição:
        pt: "Espaço Industrial dimensionado e equipado como uma Oficina de Pintura de bens em media ou baixa escala (móveis, equipamentos, pequenos veículos etc.). É preparado para montagens."
        es: "Espacio industrial de tamaño y equipamiento como taller de pintura para productos de tamaño medio o bajo (muebles, equipos, vehículos pequeños, etc.). Se prepara para las asambleas."
        en: "Industrial Space sized and equipped as a Painting Workshop for medium or low scale goods (furniture, equipment, small vehicles, etc.). It is prepared for assemblies."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: HIS
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Englobantes
        Niv4: Unidades.Autônomas
      Definição:
        pt: "Representa uma Unidade Habitacional de Interesse Social."
        es: "Representa una Unidad de Vivienda de Interés Social."
        en: "It represents a Housing Unit of Social Interest."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ Verificar em 4U.... ]"

    - Classe: Apartamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Englobantes
        Niv4: Unidades.Autônomas
      Definição:
        pt: "Representa um Apartamento de edifício residencial."
        es: "Representa un edificio residencial de apartamentos."
        en: "Represents an Apartment of residential building."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ Verificar em 4U.... ]"

    - Classe: Departamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Englobantes
        Niv4: Unidades.Autônomas
      Definição:
        pt: "Representa uma Departamento funcional administrativo de um edifício institucional."
        es: "Representa un departamento administrativo funcional de un edificio institucional."
        en: "Represents an administrative functional department of an institutional building."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ Verificar em 4U.... ]"

    - Classe: Divisão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Englobantes
        Niv4: Unidades.Autônomas
      Definição:
        pt: "Representa uma Divisão funcional administrativa de um edifício institucional."
        es: "Representa una división administrativa y funcional de un edificio institucional."
        en: "It represents an administrative functional division of an institutional building."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ Verificar em 4U.... ]"

    - Classe: Setor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Englobantes
        Niv4: Unidades.Autônomas
      Definição:
        pt: "Representa um Setor funcional administrativo de um edifício institucional."
        es: "Representa un sector administrativo y funcional de un edificio institucional."
        en: "It represents an administrative functional sector of an institutional building."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces : OST_MEPZone ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ Verificar em 4U.... ]"

    - Classe: Prédio.Indiferenciado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Prediais
        Niv4: Blocos.Edilícios
      Definição:
        pt: "Representa um Bloco Edificado que contem outras unidades autônomas sem função específica."
        es: "Representa un Bloque Construido que contiene otras unidades autónomas sin una función específica."
        en: "It represents a Built Block that contains other autonomous units without a specific function."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ 4U.26.10 ]"

    - Classe: Prédio.Casa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Prediais
        Niv4: Blocos.Edilícios
      Definição:
        pt: "Representa um Bloco Edificado que é uma Casa ou Unidade Residencial Individual."
        es: "Representa un bloque construido que es una casa o unidad residencial individual."
        en: "It represents a Built Block that is a House or Individual Residential Unit."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ 4U.26.10 ]"

    - Classe: Prédio.Residencial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Prediais
        Niv4: Blocos.Edilícios
      Definição:
        pt: "Representa um Bloco Edificado que contem outras unidades autônomas com função residencial."
        es: "Representa un Bloque Construido que contiene otras unidades autónomas con función residencial."
        en: "It represents a Built Block that contains other autonomous units with a residential function."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ 4U.26.10.02 ]"

    - Classe: Prédio.Educativo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Prediais
        Niv4: Blocos.Edilícios
      Definição:
        pt: "Representa um Bloco Edificado de uma Unidade Educativa."
        es: "Representa un bloque construido de una unidad educativa."
        en: "It represents a Built Block of an Educational Unit."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ 4U.70 ]"

    - Classe: Prédio.Hospital.SUS
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Prediais
        Niv4: Blocos.Edilícios
      Definição:
        pt: "Representa um Bloco Edificado de uma Unidade de Saúde do SUS."
        es: "Representa un bloque construido de una unidad sanitaria de la SUS."
        en: "It represents a Built Block of a SUS Health Unit."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ 4U.74.02 ]"

    - Classe: Prédio.Hospital.Privado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Prediais
        Niv4: Blocos.Edilícios
      Definição:
        pt: "Representa um Bloco Edificado de uma Unidade de Saúde da Rede Privada."
        es: "Representa un bloque construido de una unidad sanitaria de la red privada."
        en: "It represents a Built Block of a Health Unit of the Private Network."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ 4U.74.02 ]"

    - Classe: Prédio.Hospital.Conveniado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Elementos.Prediais
        Niv4: Blocos.Edilícios
      Definição:
        pt: "Representa um Bloco Edificado de uma Unidade de Saúde da Rede Privada conveniada com o SUS."
        es: "Representa un bloque construido de una unidad sanitaria de la Red Privada contratada con el SUS."
        en: "It represents a Built Block of a Health Unit of the Private Network contracted with the SUS."
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpaceSPACE ]"
      Códigos:
        código.abnt: "[ 4U.74.02 ]"

    - Classe: Zona.Definida
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Zonificação
        Niv4: Zonas.Prediais
      Definição:
        pt: "Zona espacial é uma decomposição não hierárquica e potencialmente sobreposta do projeto sob alguma condição."
        es: "La zona espacial es una descomposición no jerárquica y potencialmente superpuesta del proyecto bajo alguna condición."
        en: "Spatial zone is a non-hierarchical and potentially overlapping decomposition of the project under some condition."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZone ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Zona.de.Construção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Zonificação
        Niv4: Zonas.Prediais
      Definição:
        pt: "Zona espacial é usada para representar uma zona de construção para o processo de fabricação."
        es: "La zona espacial se utiliza para representar una zona de construcción para el proceso de fabricación."
        en: "Space zone is used to represent a construction zone for the manufacturing process."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneCONSTRUCTION ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Zona.de.Interferência
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Zonificação
        Niv4: Zonas.Prediais
      Definição:
        pt: "Zona espacial é usada para definir uma interferência entre ocorrências de Ifcspatialelement."
        es: "La zona espacial se utiliza para definir una interferencia entre ocurrencias de Ifcspatialelement."
        en: "Spatial zone is used to define an interference between occurrences of Ifcspatialelement."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneINTERFERENCE ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Zona.de.Ocupação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Zonificação
        Niv4: Zonas.Prediais
      Definição:
        pt: "Zona espacial é usada para representar uma zona de ocupação particular."
        es: "La zona espacial se utiliza para representar una zona de ocupación particular."
        en: "Spatial zone is used to represent a particular zone of occupation."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneOCCUPANCY ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Zona.de.Reserva
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Zonificação
        Niv4: Zonas.Prediais
      Definição:
        pt: "Zona espacial que representa algum tipo de reserva dentro do projeto para uso futuro."
        es: "Una zona espacial que representa algún tipo de reserva dentro del proyecto para uso futuro."
        en: "A spatial zone that represents some type of reserve within the project for future use."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneRESERVATION ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Zona.de.Transporte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Zonificação
        Niv4: Zonas.Prediais
      Definição:
        pt: "Zona espacial é usada para representar uma área primariamente dedicada à circulação de pessoas ou veículos."
        es: "La zona espacial se utiliza para representar un área dedicada principalmente a la circulación de personas o vehículos."
        en: "Spatial zone is used to represent an area primarily dedicated to the circulation of people or vehicles."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneTRANSPORT ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Zona.de.Térmica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Zonificação
        Niv4: Zonas.de.Sistemas
      Definição:
        pt: "Zona espacial é usada para representar uma zona térmica com características homogêneas."
        es: "La zona espacial se utiliza para representar una zona térmica con características homogéneas."
        en: "Space zone is used to represent a thermal zone with homogeneous characteristics."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneTHERMAL ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Zona.de.Iluminação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Zonificação
        Niv4: Zonas.de.Sistemas
      Definição:
        pt: "Zona espacial é usada para representar uma zona de iluminação; uma zona de luz natural."
        es: "La zona espacial se utiliza para representar una zona de iluminación; Una zona de luz natural."
        en: "Spatial zone is used to represent a lighting zone; a natural light zone."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneLIGHTING ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Zona.de.Ventilação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Zonificação
        Niv4: Zonas.de.Sistemas
      Definição:
        pt: "Zona espacial é usada para representar uma zona de ventilação."
        es: "La zona espacial se utiliza para representar una zona de ventilación."
        en: "Spatial zone is used to represent a ventilation zone."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneVENTILATION ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Zona.de.Segurança
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Zonificação
        Niv4: Zonas.de.Segurança
      Definição:
        pt: "Zona espacial é usada para representar uma zona para planejamento de segurança e trabalho, acessos, etc."
        es: "La zona espacial se utiliza para representar una zona para planificar la seguridad y el trabajo, accesos, etc."
        en: "Spatial zone is used to represent a zone for planning safety and work, accesses, etc."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneSECURITY ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Zona.de.Segurança.Incêndio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Zonificação
        Niv4: Zonas.de.Segurança
      Definição:
        pt: "Zona espacial é usada para representar uma zona de segurança contra incêndios, ou compartimento."
        es: "La zona espacial se utiliza para representar una zona de seguridad contra incendios, o compartimento."
        en: "Space zone is used to represent a fire safety zone, or compartment."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneFIRESAFETY ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Zona.de.Biossegurança
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Zonificação
        Niv4: Zonas.de.Segurança
      Definição:
        pt: "Zona espacial é usada para representar uma zona de biossegurança, normalmente onde a ventilação é crítica."
        es: "La zona espacial se utiliza para representar una zona de bioseguridad, normalmente donde la ventilación es crítica."
        en: "Space zone is used to represent a biosecurity zone, typically where ventilation is critical."
      Elementos:
        categoria.revit: "[ OST_ZoneEquipment : OST_MEPSystemZone : OST_MEPZone ]"
        classe.ifc: "[ IfcSpatialZoneVENTILATION ]"
      Códigos:
        código.abnt: "[ Verificar em 4A.... ]"

    - Classe: Sol
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Analítica.Espacial
        Niv4: Analema.Solar
      Definição:
        pt: "Heliodom ou Analema solar: sol."
        es: "Heliodomo solar o Analema: sol."
        en: "Solar Heliodom or Analema: sun."
      Elementos:
        categoria.revit: "[ OST_Sun ]"

    - Classe: Sol.Percurso.1
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Analítica.Espacial
        Niv4: Analema.Solar
      Definição:
        pt: "Heliodom Analema solar: caminho solar 1."
        es: "Analema Solar Heliodom: Camino Solar 1."
        en: "Heliodom Solar Analemma: Solar Path 1."
      Elementos:
        categoria.revit: "[ OST_SunPath1 ]"

    - Classe: Sol.Percurso.2
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Analítica.Espacial
        Niv4: Analema.Solar
      Definição:
        pt: "Heliodom Analema solar: caminho solar 1."
        es: "Analema Solar Heliodom: Camino Solar 1."
        en: "Heliodom Solar Analemma: Solar Path 1."
      Elementos:
        categoria.revit: "[ OST_SunPath2 ]"

    - Classe: Sol.Texto.Amanhecer
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Analítica.Espacial
        Niv4: Analema.Solar
      Definição:
        pt: "Heliodom Amanhecer: texto de saída do sol."
        es: "Heliodom Dawn: Texto desde la salida del sol."
        en: "Heliodom Dawn: Text from the exit of the sun."
      Elementos:
        categoria.revit: "[ OST_SunriseText ]"

    - Classe: Sol.Texto.Anoitecer
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Analítica.Espacial
        Niv4: Analema.Solar
      Definição:
        pt: "Heliodom Anoitecer: texto de posta do sol."
        es: "Heliodom Nightfall: mensaje de la posta do sol."
        en: "Heliodom Nightfall: text from posta do sol."
      Elementos:
        categoria.revit: "[ OST_SunsetText ]"

    - Classe: Sol.Estudo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Analítica.Espacial
        Niv4: Analema.Solar
      Definição:
        pt: "Heliodom de Estudo Solar."
        es: "Estudio Solar Heliodom."
        en: "Solar Study Heliodom."
      Elementos:
        categoria.revit: "[ OST_SunStudy ]"

    - Classe: Sol.Superfície
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Analítica.Espacial
        Niv4: Analema.Solar
      Definição:
        pt: "Heliodom Superfície do sol."
        es: "Heliodom Superficie del sol."
        en: "Heliodom Surface of the sun."
      Elementos:
        categoria.revit: "[ OST_SunSurface ]"

    - Classe: Orientação.Norte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Analítica.Espacial
        Niv4: Orientação.Solar
      Definição:
        pt: "Análise de orientação da Envoltoria. Elementos orientados ao Norte, relativos ao Norte Verdadeiro ou Solar."
        es: "Análisis de orientación del Envelope. Elementos orientados al norte, en relación con el Norte verdadero o solar."
        en: "Orientation analysis of the Envelop. North-oriented elements, relative to True or Solar North."
      Elementos:
        categoria.revit: "[ OST_GenericAnnotation ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Orientação.Sul
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Analítica.Espacial
        Niv4: Orientação.Solar
      Definição:
        pt: "Análise de orientação da Envoltoria. Elementos orientados ao Sul, relativos ao Norte Verdadeiro ou Solar."
        es: "Análisis de orientación del Envelope. Elementos orientados al sur, en relación con el norte verdadero o solar."
        en: "Orientation analysis of the Envelop. South-facing elements, relative to True or Solar North."
      Elementos:
        categoria.revit: "[ OST_GenericAnnotation ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Orientação.Leste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Analítica.Espacial
        Niv4: Orientação.Solar
      Definição:
        pt: "Análise de orientação da Envoltoria. Elementos orientados ao Leste, relativos ao Norte Verdadeiro ou Solar."
        es: "Análisis de orientación del Envelope. Elementos orientados al este, en relación con el Norte Verdadero o el Solar."
        en: "Orientation analysis of the Envelop. East-oriented elements, relative to True North or Solar."
      Elementos:
        categoria.revit: "[ OST_GenericAnnotation ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Orientação.Oeste
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Analítica.Espacial
        Niv4: Orientação.Solar
      Definição:
        pt: "Análise de orientação da Envoltoria. Elementos orientados ao Oeste, relativos ao Norte Verdadeiro ou Solar."
        es: "Análisis de orientación del Envelope. Elementos orientados hacia el Oeste, en relación con el Norte Verdadero o el Solar."
        en: "Orientation analysis of the Envelop. Elements oriented to the West, relative to True North or Solar."
      Elementos:
        categoria.revit: "[ OST_GenericAnnotation ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Símbolo.de.Norte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Espacialidades
        Niv3: Analítica.Espacial
        Niv4: Orientação.Solar
      Definição:
        pt: "Elemento simbólico de referência da posição do Norte Verdadeiro: marcador de Símbolo de Norte."
        es: "Elemento de referencia simbólico de la posición del Norte Verdadero: marcador del Símbolo Norte."
        en: "Symbolic reference element of the True North position: North Symbol marker."
      Elementos:
        categoria.revit: "[ OST_GenericAnnotation ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Campus.Existente
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Layout
        Niv4: Espaços.Existentes
      Definição:
        pt: "Campus existente"
        es: "Campus actual"
        en: "Existing campus"

    - Classe: Edifício.Existente
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Layout
        Niv4: Espaços.Existentes
      Definição:
        pt: "Edifício existente"
        es: "Edificio existente"
        en: "Existing building"

    - Classe: Bloco.Existente
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Layout
        Niv4: Espaços.Existentes
      Definição:
        pt: "Bloco Edificado existente"
        es: "Bloque de construcción existente"
        en: "Existing Building Block"

    - Classe: Zona.Existente
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Layout
        Niv4: Espaços.Existentes
      Definição:
        pt: "Zonificação existente"
        es: "Zonificación existente"
        en: "Existing zoning"
      Elementos:
        categoria.revit: "[ OST_MEPZone ]"
        classe.ifc: "[ IfcSpace ]"

    - Classe: Andar.Existente
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Layout
        Niv4: Espaços.Existentes
      Definição:
        pt: "Andar do prédio existente"
        es: "Planta del edificio existente"
        en: "Floor of existing building"
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Compartimento.Existente
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Layout
        Niv4: Espaços.Existentes
      Definição:
        pt: "Compartimento existente"
        es: "Compartimento existente"
        en: "Existing compartment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Campus.Novo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Layout
        Niv4: Espaços.Novos
      Definição:
        pt: "Novo Campus"
        es: "Nuevo campus"
        en: "New Campus"

    - Classe: Edifício.Novo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Layout
        Niv4: Espaços.Novos
      Definição:
        pt: "Novo Edifício"
        es: "Nuevo edificio"
        en: "New Building"

    - Classe: Bloco.Novo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Layout
        Niv4: Espaços.Novos
      Definição:
        pt: "Novo Bloco Edificado"
        es: "Nuevo bloque de construcción"
        en: "New Building Block"

    - Classe: Zona.Novo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Layout
        Niv4: Espaços.Novos
      Definição:
        pt: "Nova Zonificação"
        es: "Nueva zonificación"
        en: "New Zoning"
      Elementos:
        categoria.revit: "[ OST_MEPZone ]"
        classe.ifc: "[ IfcSpace ]"

    - Classe: Andar.Novo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Layout
        Niv4: Espaços.Novos
      Definição:
        pt: "Novo Andar do edifício"
        es: "Nueva planta del edificio"
        en: "New floor of the building"
      Elementos:
        categoria.revit: "[ OST_Levels : OST_LevelHeads ]"
        classe.ifc: "[ IfcBuildingStorey ]"
      Códigos:
        código.abnt: "[ 4A.07.10.07 ]"

    - Classe: Compartimento.Novo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Layout
        Niv4: Espaços.Novos
      Definição:
        pt: "Novo Compartimento"
        es: "Nuevo compartimento"
        en: "New Compartment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Móvel.Inventariado
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Layout
        Niv4: Mobiliários
      Definição:
        pt: "Móvel Inventariado"
        es: "Mobiliario Inventariado"
        en: "Inventoried Furniture"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Móvel.Novo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Layout
        Niv4: Mobiliários
      Definição:
        pt: "Móvel Novo"
        es: "Muebles nuevos"
        en: "New Furniture"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Equipamento.Inventariado
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Layout
        Niv4: Equipamentos
      Definição:
        pt: "Equipamento Inventariado"
        es: "Equipos inventariados"
        en: "Inventoried Equipment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

    - Classe: Equipamento.Novo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Layout
        Niv4: Equipamentos
      Definição:
        pt: "Equipamento Novo"
        es: "Nuevo equipamiento"
        en: "New Equipment"
      Elementos:
        categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
        classe.ifc: "[ IfcSpace ]"
      Códigos:
        código.abnt: "[ 4A.43.04 ]"

  Individuos:
    - Indivíduo:
        nome: BR_NACIONAL
        classe: De.Especificação.BR
        Fatos:
          descrição: "Conteiner principal da Especificação mínima de requisitos BIM para projetos da administração publica (Em desenvolvimento)."

    - Indivíduo:
        nome: UFRJ
        classe: Projeto
        Fatos:
          nome: "Campus Cidade Universitária de Rio de Janeiro."
          órgão: "UFRJ"
          sigla: "CIDUNI"
          descrição: "Campus Cidade Universitária de Rio de Janeiro."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."

    - Indivíduo:
        nome: UFRJ.Campus
        classe: De.Arquitetura
        Fatos:
          é.pertencente.a: "UFRJ"
          nome: "Campus Cidade Universitária de Rio de Janeiro."
          órgão: "UFRJ"
          sigla: "CIDUNI"
          descrição: "Campus Cidade Universitária de Rio de Janeiro."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."

    - Indivíduo:
        nome: CT.Conjunto
        classe: De.Arquitetura
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "UFRJ.Campus"
          nome: "UFRJ - Cidade Universitária - RJ."
          órgão: "UFRJ"
          descrição: "UFRJ - Cidade Universitária - RJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."

    - Indivíduo:
        nome: CT.Ambientes
        classe: De.Arquitetura
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "CT.Conjunto"
          nome: "Ambientes do CT."
          órgão: "UFRJ"
          descrição: "Ambientes do CT."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Rooms ]"
          tipo.revit: "Simbolo de Tag para Ambientes usado em Revit"
          classe.ifc: "[ IfcSpace ]"
          código.abnt: "[ 1D.21.11.24 : 4A.07.10.07 ]"

    - Indivíduo:
        nome: CT.Pavimentos
        classe: De.Arquitetura
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "CT.Conjunto"
          nome: "Pavimentos do CT."
          órgão: "UFRJ"
          descrição: "Pavimentos do CT."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Levels ]"
          tipo.revit: "Simbolo de tipo de Level usado em Revit"
          classe.ifc: "[ IfcBuildingStorey ]"
          código.abnt: "[ 1D.21.11.24 : 4A.07.10.07 ]"

    - Indivíduo:
        nome: Depto.Acadêmico
        classe: Departamento
        Fatos:
          é.pertencente.a: "UFRJ"
          descrição: "Ambiente utilizado por professores de uma instituição de ensino."

    - Indivíduo:
        nome: Sala.de.Aula
        classe: Ambiente.Ensino
        Fatos:
          é.pertencente.a: "UFRJ"
          descrição: "Ambiente utilizado para o ensino de disciplinas gerais, sem necessidade de equipamentos especiais."

    - Indivíduo:
        nome: Sala.LIG
        classe: Ambiente.Ensino.Informática
        Fatos:
          é.pertencente.a: "UFRJ"
          descrição: "Ambiente utilizado para o ensino de disciplinas TIC, que utilizam computadores."

    - Indivíduo:
        nome: San.Fem
        classe: Sanitário.Feminino
        Fatos:
          é.pertencente.a: "UFRJ"
          descrição: "Ambiente utilizado como sanitário feminino padrão."

    - Indivíduo:
        nome: San.Mas
        classe: Sanitário.Masculino
        Fatos:
          é.pertencente.a: "UFRJ"
          descrição: "Ambiente utilizado como sanitário masculino padrão."

    - Indivíduo:
        nome: Eq.Bancada.1
        classe: Equipamento.Inventariado
        Fatos:
          é.pertencente.a: "UFRJ"
          marca: "Deca"
          modelo: "Bancada X"
          descrição: "Bancada para os sanitários do projeto."
          categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
          tipo.revit: "Símbolo de Revit usado"
          classe.ifc: "[ IfcSanitaryTerminal ]"
          código.abnt: "[ 1D.21.31.17.11 : 3E.42 ]"

    - Indivíduo:
        nome: Eq.Vaso.1
        classe: Equipamento.Inventariado
        Fatos:
          é.pertencente.a: "UFRJ"
          marca: "Deca"
          modelo: "Vaso X"
          descrição: "Vaso sanitário para os sanitários do projeto."
          categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
          tipo.revit: "Símbolo de Revit usado"
          classe.ifc: "[ IfcSanitaryTerminal ]"
          código.abnt: "[ 1D.21.31.17.11 : 3E.42 ]"

    - Indivíduo:
        nome: Eq.Pia.1
        classe: Equipamento.Inventariado
        Fatos:
          é.pertencente.a: "UFRJ"
          marca: "Deca"
          modelo: "Pia X"
          descrição: "Pia para as bancadas sanitárias do projeto."
          categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
          tipo.revit: "Símbolo de Revit usado"
          classe.ifc: "[ IfcSanitaryTerminal ]"
          código.abnt: "[ 1D.21.31.17.11 : 3E.42 ]"

    - Indivíduo:
        nome: Eq.Mic.1
        classe: Equipamento.Inventariado
        Fatos:
          é.pertencente.a: "UFRJ"
          marca: "Deca"
          modelo: "Mictório X"
          descrição: "Mictório para sanitários masculinos do projeto."
          categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
          tipo.revit: "Símbolo de Revit usado"
          classe.ifc: "[ IfcSanitaryTerminal ]"
          código.abnt: "[ 1D.21.31.17.11 : 3E.42 ]"

    - Indivíduo:
        nome: Eq.San.F
        classe: Equipamento.Inventariado
        Fatos:
          é.pertencente.a: "UFRJ"
          é.requisito.de.hidráulica: "Eq.Bancada.1"
          é.requisito.de.hidráulica: "Eq.Vaso.1"
          é.requisito.de.hidráulica: "Eq.Pia.1"
          nome: "SAN-01"
          descrição: "Sanitário feminino."

    - Indivíduo:
        nome: Eq.San.M
        classe: Equipamento.Inventariado
        Fatos:
          é.pertencente.a: "UFRJ"
          é.requisito.de.hidráulica: "Eq.Bancada.1"
          é.requisito.de.hidráulica: "Eq.Vaso.1"
          é.requisito.de.hidráulica: "Eq.Pia.1"
          é.requisito.de.hidráulica: "Eq.Mic.1"
          nome: "SAN-02"
          descrição: "Sanitário masculino."

    - Indivíduo:
        nome: CT.Pavto1
        classe: Andar.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "CT.Conjunto"
          nome: "Pavimento 1"
          órgão: "UFRJ"
          descrição: "1° Pavimento do Edifício."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Levels ]"
          tipo.revit: "Simbolo de tipo de Level usado em Revit"
          classe.ifc: "[ IfcBuildingStorey ]"
          código.abnt: "[ 1D.21.11.24 : 4A.07.10.07 ]"

    - Indivíduo:
        nome: CT.Pavto2
        classe: Andar.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "CT.Conjunto"
          nome: "Pavimento 2"
          órgão: "UFRJ"
          descrição: "2° Pavimento do Edifício."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Levels ]"
          tipo.revit: "Simbolo de tipo de Level usado em Revit"
          classe.ifc: "[ IfcBuildingStorey ]"
          código.abnt: "[ 1D.21.11.24 : 4A.07.10.07 ]"

    - Indivíduo:
        nome: CT.Pavto3
        classe: Andar.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "CT.Conjunto"
          nome: "Pavimento 3"
          órgão: "UFRJ"
          descrição: "3° Pavimento do Edifício."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Levels ]"
          tipo.revit: "Simbolo de tipo de Level usado em Revit"
          classe.ifc: "[ IfcBuildingStorey ]"
          código.abnt: "[ 1D.21.11.24 : 4A.07.10.07 ]"

    - Indivíduo:
        nome: CT.Pavto4
        classe: Andar.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "CT.Conjunto"
          nome: "Pavimento 4"
          órgão: "UFRJ"
          descrição: "4° Pavimento do Edifício."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Levels ]"
          tipo.revit: "Simbolo de tipo de Level usado em Revit"
          classe.ifc: "[ IfcBuildingStorey ]"
          código.abnt: "[ 1D.21.11.24 : 4A.07.10.07 ]"

    - Indivíduo:
        nome: Prédio.CT
        classe: Edifício.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "UFRJ.Campus"
          nome: "Centro de Tecnologia"
          órgão: "UFRJ"
          sigla: "CT"
          unidade.académica: "CT"
          descrição: "Bloco do Centro de Tecnologia da UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Prédio.Gremio
        classe: Edifício.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "UFRJ.Campus"
          nome: "Gremio da Coppe"
          órgão: "UFRJ"
          sigla: "GREMIO"
          unidade.académica: "COPPE"
          descrição: "Bloco da COPPE na UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Prédio.IMA
        classe: Edifício.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "UFRJ.Campus"
          nome: "Instituto de Macromoléculas"
          órgão: "UFRJ"
          sigla: "IMA"
          unidade.académica: "CT"
          descrição: "Bloco do Centro de Tecnologia da UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Prédio.IVIG
        classe: Edifício.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "UFRJ.Campus"
          nome: "Instituto Virtual Internacional de Mudanças Globais"
          órgão: "UFRJ"
          sigla: "IVIG"
          unidade.académica: "COPPE"
          descrição: "Bloco da COPPE."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Prédio.LNDC
        classe: Edifício.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "UFRJ.Campus"
          nome: "Laboratório de Ensaios Não destrutivos, Corrosão e Revestimento Anti-corrosivo"
          órgão: "UFRJ"
          sigla: "LNDC"
          unidade.académica: "COPPE"
          descrição: "Bloco da COPPE."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Prédio.GEO
        classe: Edifício.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "UFRJ.Campus"
          nome: "Laboratório de Geotécnica"
          órgão: "UFRJ"
          sigla: "LABGEO"
          unidade.académica: "COPPE"
          descrição: "Bloco da COPPE."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Bloco.J
        classe: Edifício.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "UFRJ.Campus"
          nome: "Bloco J"
          órgão: "UFRJ"
          sigla: "J"
          unidade.académica: "IMA"
          descrição: "Bloco do Insituto de Macromoléculas."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Bloco.K
        classe: Edifício.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "UFRJ.Campus"
          nome: "Bloco K"
          órgão: "UFRJ"
          sigla: "K"
          unidade.académica: "POLI-COPPE"
          descrição: "Bloco K da POLI-COPPE na UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Bloco.L
        classe: Edifício.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "UFRJ.Campus"
          nome: "Bloco L"
          órgão: "UFRJ"
          sigla: "L"
          unidade.académica: "COPPE"
          descrição: "Bloco L da COPPE na UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Bloco.M
        classe: Edifício.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "UFRJ.Campus"
          nome: "Bloco M"
          órgão: "UFRJ"
          sigla: "M"
          unidade.académica: "COPPE"
          descrição: "Bloco M da COPPE na UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Bloco.N
        classe: Edifício.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "UFRJ.Campus"
          nome: "Bloco N"
          órgão: "UFRJ"
          sigla: "N"
          unidade.académica: "COPPE"
          descrição: "Bloco N da COPPE na UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Bloco.O
        classe: Edifício.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "UFRJ.Campus"
          nome: "Bloco O"
          órgão: "UFRJ"
          sigla: "O"
          unidade.académica: "COPPE"
          descrição: "Bloco O da COPPE na UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Bloco.P
        classe: Edifício.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "UFRJ.Campus"
          nome: "Bloco P"
          órgão: "UFRJ"
          sigla: "P"
          unidade.académica: "COPPE"
          descrição: "Bloco P da COPPE na UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Bloco.Q
        classe: Edifício.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "UFRJ.Campus"
          nome: "Bloco Q"
          órgão: "UFRJ"
          sigla: "Q"
          unidade.académica: "COPPE"
          descrição: "Bloco Q da COPPE na UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Coppe2
        classe: Edifício.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "UFRJ.Campus"
          nome: "Instituto Alberto Luiz Coimbra."
          órgão: "UFRJ"
          sigla: "COPPE"
          unidade.académica: "COPPE"
          descrição: "Segunda Sede da COPPE, conhecida como COPPE 2 com novos blocos edificados."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Coppe1
        classe: Zona.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Prédio.CT"
          é.dentro.de: "Bloco.F"
          é.dentro.de: "Bloco.G"
          é.dentro.de: "Bloco.H"
          é.dentro.de: "Bloco.I"
          nome: "Instituto Alberto Luiz Coimbra."
          órgão: "UFRJ"
          sigla: "COPPE"
          unidade.académica: "COPPE"
          descrição: "Primeira Sede da COPPE, distribuida dentro dos Blocos do prédio do CT."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Escola.Politécnica
        classe: Zona.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Prédio.CT"
          é.dentro.de: "Bloco.A"
          é.dentro.de: "Bloco.AB"
          é.dentro.de: "Bloco.ABC"
          é.dentro.de: "Bloco.B"
          é.dentro.de: "Bloco.C"
          é.dentro.de: "Bloco.D"
          nome: "Escola Politécnica"
          órgão: "UFRJ"
          sigla: "POLI"
          unidade.académica: "POLI"
          descrição: "Bloco da POLI na UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Escola.de.Química
        classe: Zona.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Prédio.CT"
          é.dentro.de: "Bloco.E"
          nome: "Escola de Química"
          órgão: "UFRJ"
          sigla: "EQ"
          unidade.académica: "CCMN"
          descrição: "Bloco do CCMN na UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Instituto.de.Química
        classe: Zona.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Prédio.CT"
          é.dentro.de: "Bloco.A"
          nome: "Instituto de Química"
          órgão: "UFRJ"
          sigla: "IQ"
          unidade.académica: "CCMN"
          descrição: "Bloco do CCMN na UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Instituto.de.Fisica
        classe: Zona.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Prédio.CT"
          é.dentro.de: "Bloco.A"
          nome: "Instituto de Física"
          órgão: "UFRJ"
          sigla: "IF"
          unidade.académica: "CCMN"
          descrição: "Bloco do CCMN na UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Instituto.de.Matemática
        classe: Zona.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Prédio.CT"
          é.dentro.de: "Bloco.B"
          nome: "Instituto de Matemática"
          órgão: "UFRJ"
          sigla: "IM"
          unidade.académica: "CCMN"
          descrição: "Bloco do CCMN na UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Bloco.A
        classe: Bloco.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Prédio.CT"
          nome: "Bloco A"
          órgão: "UFRJ"
          sigla: "A"
          unidade.académica: "POLI"
          descrição: "Bloco da POLI A no CT da UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Bloco.AB
        classe: Bloco.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Prédio.CT"
          nome: "Bloco AB"
          órgão: "UFRJ"
          sigla: "AB"
          unidade.académica: "POLI"
          descrição: "Bloco da POLI AB no CT da UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Bloco.ABC
        classe: Bloco.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Prédio.CT"
          nome: "Bloco ABC"
          órgão: "UFRJ"
          sigla: "ABC"
          unidade.académica: "POLI"
          descrição: "Bloco da POLI ABC no CT da UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Bloco.B
        classe: Bloco.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Prédio.CT"
          nome: "Bloco B"
          órgão: "UFRJ"
          sigla: "B"
          unidade.académica: "POLI"
          descrição: "Bloco da POLI B no CT da UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Bloco.C
        classe: Bloco.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Prédio.CT"
          nome: "Bloco C"
          órgão: "UFRJ"
          sigla: "C"
          unidade.académica: "POLI"
          descrição: "Bloco da POLI C no CT da UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Bloco.D
        classe: Bloco.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Prédio.CT"
          nome: "Bloco D"
          órgão: "UFRJ"
          sigla: "D"
          unidade.académica: "POLI"
          descrição: "Bloco da POLI D no CT da UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Bloco.E
        classe: Bloco.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Prédio.CT"
          nome: "Bloco E"
          órgão: "UFRJ"
          sigla: "E"
          unidade.académica: "Escola de Química"
          descrição: "Bloco da E da Escola de Química no CT da UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Bloco.F
        classe: Bloco.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Prédio.CT"
          nome: "Bloco F"
          órgão: "UFRJ"
          sigla: "F"
          unidade.académica: "POLI-COPPE"
          descrição: "Bloco da POLI-COPPE F no CT da UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Bloco.G
        classe: Bloco.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Prédio.CT"
          nome: "Bloco G"
          órgão: "UFRJ"
          sigla: "G"
          unidade.académica: "POLI-COPPE"
          descrição: "Bloco da POLI-COPPE G no CT da UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Bloco.H
        classe: Bloco.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Prédio.CT"
          nome: "Bloco H"
          órgão: "UFRJ"
          sigla: "H"
          unidade.académica: "POLI-COPPE"
          descrição: "Bloco da POLI-COPPE H no CT da UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Bloco.I
        classe: Bloco.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Prédio.CT"
          nome: "Bloco I"
          órgão: "UFRJ"
          sigla: "I"
          unidade.académica: "POLI-COPPE"
          descrição: "Bloco da POLI-COPPE I no CT da UFRJ."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Instituição de Ensino Superior."
          categoria.revit: "[ OST_Mass ]"
          tipo.revit: "Nome da Família de Massa ou Massa InPlace dada em Revit"
          código.abnt: "[ 1D.21.11.24 : 4U ]"

    - Indivíduo:
        nome: Sala.D101
        classe: Compartimento.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Bloco.D"
          nome: "Departamento de Expressão Gráfica"
          órgão: "UFRJ"
          ambiente.código: "D101"
          unidade.académica: "POLI"
          descrição: "Departamento de Expressão Gráfica da Escola Politécnica."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Departamento de Expressão Gráfica da Escola Politécnica."
          categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "Nome da familia Room Tag usada em Revit"
          classe.ifc: "[ IfcSpace ]"
          código.abnt: "[ 1D.21.11.24 : 4A ]"

    - Indivíduo:
        nome: Sala.D203
        classe: Compartimento.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Bloco.D"
          nome: "Departamento de Estruturas"
          órgão: "UFRJ"
          ambiente.código: "D203"
          unidade.académica: "POLI"
          descrição: "Departamento de Estruturas da Escola Politécnica."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Departamento de Estruturas da Escola Politécnica."
          categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "Nome da familia Room Tag usada em Revit"
          classe.ifc: "[ IfcSpace ]"
          código.abnt: "[ 1D.21.11.24 : 4A ]"

    - Indivíduo:
        nome: Sala.D104
        classe: Compartimento.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Bloco.D"
          nome: "Laboratório de Informática"
          órgão: "UFRJ"
          ambiente.código: "D104"
          unidade.académica: "POLI"
          descrição: "LIG da POLI dedicado ao ensino de Expressão Gráfica."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "LIG da POLI dedicado ao ensino de Expressão Gráfica."
          categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "Nome da familia Room Tag usada em Revit"
          classe.ifc: "[ IfcSpace ]"
          código.abnt: "[ 1D.21.11.24 : 4A ]"

    - Indivíduo:
        nome: Sala.D105
        classe: Compartimento.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Bloco.D"
          nome: "Sala de aula D105"
          órgão: "UFRJ"
          ambiente.código: "D105"
          unidade.académica: "POLI"
          descrição: "Sala de aula de desenho com pranchetas."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Sala de aula de Desenho com pranchetas."
          categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "Nome da familia Room Tag usada em Revit"
          classe.ifc: "[ IfcSpace ]"
          código.abnt: "[ 1D.21.11.24 : 4A ]"

    - Indivíduo:
        nome: Sala.D107
        classe: Compartimento.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Bloco.D"
          nome: "Sala de aula D107"
          órgão: "UFRJ"
          ambiente.código: "D107"
          unidade.académica: "POLI"
          descrição: "Sala de aula de desenho com pranchetas."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Sala de aula de Desenho com pranchetas."
          categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "Nome da familia Room Tag usada em Revit"
          classe.ifc: "[ IfcSpace ]"
          código.abnt: "[ 1D.21.11.24 : 4A ]"

    - Indivíduo:
        nome: Sala.D111
        classe: Compartimento.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Bloco.D"
          nome: "Sala de aula D111"
          órgão: "UFRJ"
          ambiente.código: "D111"
          unidade.académica: "POLI"
          descrição: "Sala de aula de desenho com pranchetas."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Sala de aula de Desenho com pranchetas."
          categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "Nome da familia Room Tag usada em Revit"
          classe.ifc: "[ IfcSpace ]"
          código.abnt: "[ 1D.21.11.24 : 4A ]"

    - Indivíduo:
        nome: Sala.D115
        classe: Compartimento.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Bloco.D"
          nome: "Sala de aula D115 - Revoluti."
          órgão: "UFRJ"
          ambiente.código: "D115"
          unidade.académica: "POLI"
          descrição: "Laboratório de Informática LIG - Revoluti."
          identificador.ifc: "ID da Instância ou GlobalID."
          uso: "Laboratório de Informática LIG - Revoluti."
          categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "Nome da familia Room Tag usada em Revit"
          classe.ifc: "[ IfcSpace ]"
          código.abnt: "[ 1D.21.11.24 : 4A ]"

    - Indivíduo:
        nome: Sanit.Fem.1D
        classe: Compartimento.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Bloco.D"
          é.requisito.de.hidráulica: "Eq.San.F"
          nome: "S. Fem."
          órgão: "UFRJ"
          ambiente.código: "DSan1"
          unidade.académica: "POLI"
          descrição: "Sanitário Feminino localizado no 1° pavimento do Bloco D do CT."
          identificador.ifc: "ID da Instância ou GlobalID."
          categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "Nome da familia Room Tag usada em Revit"
          classe.ifc: "[ IfcSpace ]"
          código.abnt: "[ 1D.21.11.24 : 4A ]"

    - Indivíduo:
        nome: Sanit.Mas.1D
        classe: Compartimento.Existente
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Bloco.D"
          é.requisito.de.hidráulica: "Eq.San.M"
          nome: "S. Masc."
          órgão: "UFRJ"
          ambiente.código: "DSan2"
          unidade.académica: "POLI"
          descrição: "Sanitário Masculino localizado no 1° pavimento do Bloco D do CT."
          identificador.ifc: "ID da Instância ou GlobalID."
          categoria.revit: "[ OST_Rooms : OST_MEPSpaces ]"
          tipo.revit: "Nome da familia Room Tag usada em Revit"
          classe.ifc: "[ IfcSpace ]"
          código.abnt: "[ 1D.21.11.24 : 4A ]"

    - Indivíduo:
        nome: Mesa.01
        classe: Móvel.Inventariado
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Sala.D115"
          número.de.inventário: "inv.m.10001"
          item.de.inventário: "Mesa de computador articulada 60x60"
          descrição: "Mesa de computador inventariada"
          ponto.xyz: "[ 10.0 29.0 0.0 ]"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "Nome da familia de Mobiliário usado em Revit"
          classe.ifc: "[ IfcFurniture ]"
          código.abnt: "[ 1D.21.11.24 ]"

    - Indivíduo:
        nome: Mesa.02
        classe: Móvel.Inventariado
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Sala.D115"
          número.de.inventário: "inv.m.10002"
          item.de.inventário: "Mesa de computador articulada 60x60"
          descrição: "Mesa de computador inventariada"
          ponto.xyz: "[ 12.0 29.0 0.0 ]"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "Nome da familia de Mobiliário usado em Revit"
          classe.ifc: "[ IfcFurniture ]"
          código.abnt: "[ 1D.21.11.24 ]"

    - Indivíduo:
        nome: Mesa.03
        classe: Móvel.Inventariado
        Fatos:
          é.pertencente.a: "UFRJ"
          é.dentro.de: "Sala.D115"
          número.de.inventário: "inv.m.10003"
          item.de.inventário: "Mesa de computador articulada 60x60"
          descrição: "Mesa de computador inventariada"
          ponto.xyz: "[ 14.0 29.0 0.0 ]"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "Nome da familia de Mobiliário usado em Revit"
          classe.ifc: "[ IfcFurniture ]"
          código.abnt: "[ 1D.21.11.24 ]"

---
