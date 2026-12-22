---
type: IDS_BR_EST
título: Arquivo de consulta do tema IDS_BR_EST
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 22/12/2026 14:07:31
---
```yaml

Ontologia:
  Informação:
          DataHora: "22/12/2026 14:06:30"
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
        en: "Declares the need for the requirement (mandatory, optional, or prohibited)."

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
        en: "Declares a set of IFC Pset properties."

    - Classe: CPset
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Propriedades
      Definição:
        pt: "Declara um conjunto customizado de propriedades CPset de IFC."
        es: "Declara un conjunto personalizado de propiedades IFC CPset."
        en: "Declares a custom set of IFC CPset properties."

    - Classe: Propriedade
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Propriedades
      Definição:
        pt: "Declara uma propriedade de IFC."
        es: "Declara una propiedad IFC."
        en: "Declares an IFC property."

    - Classe: GlobalId
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC GlobalId."
        es: "Declara el atributo nativo del IFC GlobalId."
        en: "Declares the native attribute of the IFC GlobalId."

    - Classe: Description
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC Description."
        es: "Declara el atributo nativo de la Descripción IFC."
        en: "Declares the native attribute of IFC Description."

    - Classe: ObjectType
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC ObjectType. Tipo customizado (usado quando PredefinedType é USERDEFINED)."
        es: "Declara el atributo nativo de IFC ObjectType. Custom Type (usado cuando PredefinedType es USERDEFINED)."
        en: "Declares the native attribute of IFC ObjectType. Custom Type (used when PredefinedType is USERDEFINED)."

    - Classe: Tag
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC Tag. Incorpora o ID de Revit como valor."
        es: "Declara el atributo nativo de la etiqueta IFC. Incorpora el ID de Revit como valor."
        en: "Declares the native attribute of the IFC Tag. Embodied the ID of Revit as a value."

    - Classe: LongName
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC LongName."
        es: "Declara el atributo nativo de IFC LongName."
        en: "Declares the native attribute of IFC LongName."

    - Classe: Valor.Específico
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Valores
      Definição:
        pt: "Declara um valor especificado."
        es: "Declara un valor especificado."
        en: "Declares a specified value."

    - Classe: Valor.Estático
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Valores
      Definição:
        pt: "Declara um valor fixo ou estático."
        es: "Declara un valor fijo o estático."
        en: "Declares a fixed or static value."

    - Classe: Valor.Dinâmico
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Valores
      Definição:
        pt: "Declara um valor modificável ou dinâmico com Regex"
        es: "Declara un valor modificable o dinámico con Regex."
        en: "Declares a modifiable or dynamic value with Regex"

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

    - Classe: BR.A.Edificação
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo à Edificação."
        es: "Declara que es un requisito de construcción."
        en: "Declare that it is a Building Requirement."

    - Classe: BR.A.Edificação.Pavimento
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

    - Classe: BR.E.Fundação.Direta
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

    - Classe: BR.I.Avac.Difusor
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Avac Difusores."
        es: "Declara que es un requisito relacionado con difusores y terminales de Avac."
        en: "Declare that it is a requirement related to Avac Diffusers."

    - Classe: BR.I.Avac.Duto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Avac Dutos."
        es: "Declara que es un requisito relacionado con conductos de Avac."
        en: "Declare that it is a Requirement related to Avac Ducts."

    - Classe: BR.I.Avac.Equipamento
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Avac Equipamentos."
        es: "Declara que es un requisito relacionado con equipos de AVAC."
        en: "Declare that it is a Requirement related to AVAC Equipment."

    - Classe: BR.I.Elétrica.Circuito
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Elétrica Circuitos."
        es: "Declara que es un requisito relacionado con circuitos eléctricos."
        en: "Declare that it is a Requirement related to Electrical Circuits."

    - Classe: BR.I.Elétrica.Disjuntor
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Elétrica Disjuntores."
        es: "Declara que es un requisito relacionado con interruptores eléctricos."
        en: "Declare that it is a requirement related to electrical circuit breakers."

    - Classe: BR.I.Elétrica.Eletroduto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Elétrica Eletrodutos."
        es: "Declara que es un requisito relacionado con conductos de eléctrica."
        en: "Declare that it is a Requirement related to Electrical Pipelines."

    - Classe: BR.I.Elétrica.Interruptor
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Elétrica Interruptores."
        es: "Declara que es un requisito relacionado con interruptores eléctricos."
        en: "Declare that it is a requirement related to Electrical Switches."

    - Classe: BR.I.Elétrica.Quadro
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Elétrica Quadros."
        es: "Declara que es un requisito relacionado con quadros e tableros eléctricos."
        en: "Declare that it is a Requirement related to Electrical Frames."

    - Classe: BR.I.Elétrica.Tomada
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Elétrica Tomadas."
        es: "Declara que es un requisito relacionado con enchufes eléctricos."
        en: "Declare that it is a Requirement related to electrical outlets."

    - Classe: BR.I.Equipamento.Sanitário
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Equipamento Sanitário."
        es: "Declara que es un requisito relacionado con equipamiento sanitario."
        en: "Declare that it is a Requirement related to Sanitary Equipment."

    - Classe: BR.I.Esgotos.Caixa
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Esgotos Caixas."
        es: "Declara que es un requisito relacionado con cajas de desagües."
        en: "Declare that it is a Requirement related to Sewage Boxes."

    - Classe: BR.I.Esgotos.Tubo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Esgotos Tubulações."
        es: "Declara que es un requisito relacionado con tuberías de desagües"
        en: "Declare that it is a Requirement related to Sewage Pipelines."

    - Classe: BR.I.Hidráulica.Conexão
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Hidráulica Conexões."
        es: "Declara que es un requisito relacionado con conexiones hidráulicas."
        en: "Declare that it is a Requirement related to Hydraulic Connections."

    - Classe: BR.I.Hidráulica.Registro
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Hidráulica Válvulas e Registros."
        es: "Declara que es un requisito relacionado con registros y válvulas hidráulicas."
        en: "Declare that it is a requirement related to Hydraulic Valves and Valves."

    - Classe: BR.I.Hidráulica.Reserva
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Hidráulica Reservatórios."
        es: "Declara que es un requisito relacionado con tanques de agua."
        en: "Declare that it is a Requirement related to Hydraulic Reservoirs."

    - Classe: BR.I.Hidráulica.Tubo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Hidráulica Tubulações."
        es: "Declara que es un requisito relacionado con tuberías hidráulicas."
        en: "Declare that it is a requirement related to Hydraulic Pipelines."

    - Classe: BR.I.Luminotécnica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a elementos de Luminotécnica."
        es: "Declara que es un requisito relacionado con técnicas de iluminación."
        en: "Declare that it is a Requirement related to lighting technics."

    - Classe: BR.P.Incêndio.Combate
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Incêndio Combate."
        es: "Declara que es un requisito relacionado con dispositivos de combate a incendios."
        en: "Declare that it is a Requirement related to Fire Fighting."

    - Classe: BR.P.Incêndio.Detector
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Incêndio Detectores."
        es: "Declara que es un requisito relacionado con detectores para el combate a incendio."
        en: "Declare that it is a Requirement related to Fire Detectors."

    - Classe: BR.P.SPDA
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a SPDA."
        es: "Declara que es un requisito relacionado con descargas atmosféricas SPDA."
        en: "Declare that it is a requirement related to SPDA."

    - Classe: BR.Predial
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação Predial catalogada pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación de Edificio catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Building Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Espacial
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação Espacial Funcional catalogada pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación Espacial Funcional catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Functional Spatial Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Terreno
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação do Terreno catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación del Terreno catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Site Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Geo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Georreferenciamento (GIS) catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación de Georreferenciación (GIS) catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a GIS Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Projetual
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Projeto catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación de Proyecto catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Project Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Luminotécnica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Luminitécnica catalogada pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación de Luminitechnics catalogada por la Estrategia Nacional BIM BR."
        en: "Declares that it is a Luminitechnics Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Incêndio
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Incêndio catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación de Incendio catalogada por la Estrategia Nacional BIM BR."
        en: "Declares that it is a Fire Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Prot.Atmosférica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Proteção Atmosférica catalogada pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación de Protección Atmosférica catalogada por la Estrategia Nacional BIM BR."
        en: "Declares that it is an Atmospheric Protection Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Arquitetura
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Arquitetura catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación de Arquitectura catalogada por la Estrategia Nacional BIM BR."
        en: "Declares that it is an Architecture Specification cataloged by the National BIM Strategy BR."

    - Classe: BR.Estrutura
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Estrutura catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación de Estructura catalogada por la Estrategia Nacional BIM BR."
        en: "Declares that it is a Structure Specification cataloged by the National BIM Strategy BR."

    - Classe: BR.Instalação
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Instalação catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación de Instalación catalogada por la Estrategia Nacional BIM BR."
        en: "Declares that it is an Installation Specification cataloged by the National BIM BR Strategy."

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
        en: "Declares the need for the requirement (mandatory, optional, or prohibited)."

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
        en: "Declares a set of IFC Pset properties."

    - Classe: CPset
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Propriedades
      Definição:
        pt: "Declara um conjunto customizado de propriedades CPset de IFC."
        es: "Declara un conjunto personalizado de propiedades IFC CPset."
        en: "Declares a custom set of IFC CPset properties."

    - Classe: Propriedade
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Propriedades
      Definição:
        pt: "Declara uma propriedade de IFC."
        es: "Declara una propiedad IFC."
        en: "Declares an IFC property."

    - Classe: GlobalId
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC GlobalId."
        es: "Declara el atributo nativo del IFC GlobalId."
        en: "Declares the native attribute of the IFC GlobalId."

    - Classe: Description
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC Description."
        es: "Declara el atributo nativo de la Descripción IFC."
        en: "Declares the native attribute of IFC Description."

    - Classe: ObjectType
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC ObjectType. Tipo customizado (usado quando PredefinedType é USERDEFINED)."
        es: "Declara el atributo nativo de IFC ObjectType. Custom Type (usado cuando PredefinedType es USERDEFINED)."
        en: "Declares the native attribute of IFC ObjectType. Custom Type (used when PredefinedType is USERDEFINED)."

    - Classe: Tag
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC Tag. Incorpora o ID de Revit como valor."
        es: "Declara el atributo nativo de la etiqueta IFC. Incorpora el ID de Revit como valor."
        en: "Declares the native attribute of the IFC Tag. Embodied the ID of Revit as a value."

    - Classe: LongName
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Atributos.Nativos
      Definição:
        pt: "Declara o atributo nativo do IFC LongName."
        es: "Declara el atributo nativo de IFC LongName."
        en: "Declares the native attribute of IFC LongName."

    - Classe: Valor.Específico
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Valores
      Definição:
        pt: "Declara um valor especificado."
        es: "Declara un valor especificado."
        en: "Declares a specified value."

    - Classe: Valor.Estático
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Valores
      Definição:
        pt: "Declara um valor fixo ou estático."
        es: "Declara un valor fijo o estático."
        en: "Declares a fixed or static value."

    - Classe: Valor.Dinâmico
      Hierarquia:
        Niv1: Conceitos
        Niv2: IDS
        Niv3: Especificações
        Niv4: Valores
      Definição:
        pt: "Declara um valor modificável ou dinâmico com Regex"
        es: "Declara un valor modificable o dinámico con Regex."
        en: "Declares a modifiable or dynamic value with Regex"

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
        pt: "Declara que é um Requisito relativo a Avac Dutos."
        es: "Declara que es un requisito relacionado con conductos de Avac."
        en: "Declare that it is a Requirement related to Avac Ducts."

    - Classe: BR.I.Avac.Equipamento
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Avac Equipamentos."
        es: "Declara que es un requisito relacionado con equipos de AVAC."
        en: "Declare that it is a Requirement related to AVAC Equipment."

    - Classe: BR.I.Avac.Terminal
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Avac Difusores."
        es: "Declara que es un requisito relacionado con difusores y terminales de Avac."
        en: "Declare that it is a requirement related to Avac Diffusers."

    - Classe: BR.I.Elétrica.Circuito
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Elétrica Circuitos."
        es: "Declara que es un requisito relacionado con circuitos eléctricos."
        en: "Declare that it is a Requirement related to Electrical Circuits."

    - Classe: BR.I.Elétrica.Disjuntor
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Elétrica Disjuntores."
        es: "Declara que es un requisito relacionado con interruptores eléctricos."
        en: "Declare that it is a requirement related to electrical circuit breakers."

    - Classe: BR.I.Elétrica.Eletroduto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Elétrica Eletrodutos."
        es: "Declara que es un requisito relacionado con conductos de eléctrica."
        en: "Declare that it is a Requirement related to Electrical Pipelines."

    - Classe: BR.I.Elétrica.Interruptor
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Elétrica Interruptores."
        es: "Declara que es un requisito relacionado con interruptores eléctricos."
        en: "Declare that it is a requirement related to Electrical Switches."

    - Classe: BR.I.Elétrica.Quadro
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Elétrica Quadros."
        es: "Declara que es un requisito relacionado con quadros e tableros eléctricos."
        en: "Declare that it is a Requirement related to Electrical Frames."

    - Classe: BR.I.Elétrica.SPDA
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a SPDA."
        es: "Declara que es un requisito relacionado con descargas atmosféricas SPDA."
        en: "Declare that it is a requirement related to SPDA."

    - Classe: BR.I.Elétrica.Tomada
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Elétrica Tomadas."
        es: "Declara que es un requisito relacionado con enchufes eléctricos."
        en: "Declare that it is a Requirement related to electrical outlets."

    - Classe: BR.I.Esgoto.Caixa
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Esgotos Caixas."
        es: "Declara que es un requisito relacionado con cajas de desagües."
        en: "Declare that it is a Requirement related to Sewage Boxes."

    - Classe: BR.I.Esgoto.Equipamento
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Equipamento Sanitário."
        es: "Declara que es un requisito relacionado con equipamiento sanitario."
        en: "Declare that it is a Requirement related to Sanitary Equipment."

    - Classe: BR.I.Luminotécnica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a elementos de Luminotécnica."
        es: "Declara que es un requisito relacionado con técnicas de iluminación."
        en: "Declare that it is a Requirement related to lighting technics."

    - Classe: BR.I.Tubulação.Conexão
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Hidráulica Conexões."
        es: "Declara que es un requisito relacionado con conexiones hidráulicas."
        en: "Declare that it is a Requirement related to Hydraulic Connections."

    - Classe: BR.I.Tubulação.Registro
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Hidráulica Válvulas e Registros."
        es: "Declara que es un requisito relacionado con registros y válvulas hidráulicas."
        en: "Declare that it is a requirement related to Hydraulic Valves and Valves."

    - Classe: BR.I.Tubulação.Reservatório
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Hidráulica Reservatórios."
        es: "Declara que es un requisito relacionado con tanques de agua."
        en: "Declare that it is a Requirement related to Hydraulic Reservoirs."

    - Classe: BR.I.Tubulação.Tubo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Hidráulica Tubulações."
        es: "Declara que es un requisito relacionado con tuberías hidráulicas."
        en: "Declare that it is a requirement related to Hydraulic Pipelines."

    - Classe: BR.P.Incêndio.Combate
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Incêndio Combate."
        es: "Declara que es un requisito relacionado con dispositivos de combate a incendios."
        en: "Declare that it is a Requirement related to Fire Fighting."

    - Classe: BR.P.Incêndio.Detector
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Específico
      Definição:
        pt: "Declara que é um Requisito relativo a Incêndio Detectores."
        es: "Declara que es un requisito relacionado con detectores para el combate a incendio."
        en: "Declare that it is a Requirement related to Fire Detectors."

    - Classe: BR.Predial
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação Predial catalogada pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación de Edificio catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Building Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Espacial
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação Espacial Funcional catalogada pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación Espacial Funcional catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Functional Spatial Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Terreno
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação do Terreno catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación del Terreno catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Site Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Geo
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Georreferenciamento (GIS) catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación de Georreferenciación (GIS) catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a GIS Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Projetual
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Projeto catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación de Proyecto catalogada por la Estrategia Nacional BIM BR."
        en: "Declare that it is a Project Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Luminotécnica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Luminitécnica catalogada pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación de Luminitechnics catalogada por la Estrategia Nacional BIM BR."
        en: "Declares that it is a Luminitechnics Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Incêndio
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Incêndio catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación de Incendio catalogada por la Estrategia Nacional BIM BR."
        en: "Declares that it is a Fire Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Prot.Atmosférica
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Proteção Atmosférica catalogada pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación de Protección Atmosférica catalogada por la Estrategia Nacional BIM BR."
        en: "Declares that it is an Atmospheric Protection Specification cataloged by the National BIM BR Strategy."

    - Classe: BR.Arquitetura
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Arquitetura catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación de Arquitectura catalogada por la Estrategia Nacional BIM BR."
        en: "Declares that it is an Architecture Specification cataloged by the National BIM Strategy BR."

    - Classe: BR.Estrutura
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Estrutura catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación de Estructura catalogada por la Estrategia Nacional BIM BR."
        en: "Declares that it is a Structure Specification cataloged by the National BIM Strategy BR."

    - Classe: BR.Instalação
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Especificação.BR
        Niv3: Requisitos.BR
        Niv4: BR.Disciplinar
      Definição:
        pt: "Declara que é uma Especificação de Instalação catalogado pela da Estratégia Nacional BIM BR."
        es: "Declara que es una Especificación de Instalación catalogada por la Estrategia Nacional BIM BR."
        en: "Declares that it is an Installation Specification cataloged by the National BIM BR Strategy."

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
          método.revit: "Especificacao_BR"
          ids.descrição: "Conteiner de especificações do Catálogo Nacional de Requisitos. Em Fase de desenvolvimento."
          ids.id: "BIM_BR - BR_Req_Nacional"

    - Indivíduo:
        nome: BR_Req_de_Armadura
        classe: BR.Estrutura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          método.revit: "Especificacao_BR"
          ids.descrição: "Conteiner de especificação de Armaduras estruturais do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Armadura"
          ids.nome: "Requisitos de Armadura"
          req.instrução: "Conteiner de especificação de Armaduras estruturais do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: Req_ARM_001
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-07 - Objeto: Armadura - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_001"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F3 - Código: E-07 - Objeto: Armadura - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ U-06 | U-08 | U-09 | U-10 ]"

    - Indivíduo:
        nome: Req_ARM_002
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-07 - Objeto: Armadura - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_002"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F4 - Código: E-07 - Objeto: Armadura - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ U-06 | U-08 | U-09 | U-10 ]"

    - Indivíduo:
        nome: Req_ARM_003
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-07 - Objeto: Armadura - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_003"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F5 - Código: E-07 - Objeto: Armadura - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ U-06 | U-08 | U-09 | U-10 ]"

    - Indivíduo:
        nome: Req_ARM_004
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-07 - Objeto: Armadura - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_004"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F6 - Código: E-07 - Objeto: Armadura - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ U-06 | U-08 | U-09 | U-10 ]"

    - Indivíduo:
        nome: Req_ARM_005
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-07 - Objeto: Armadura - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_005"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F5 - Código: E-07 - Objeto: Armadura - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "U-10"

    - Indivíduo:
        nome: Req_ARM_006
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-07 - Objeto: Armadura - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_006"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F6 - Código: E-07 - Objeto: Armadura - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "U-10"

    - Indivíduo:
        nome: Req_ARM_007
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-07 - Objeto: Armadura - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_007"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F0 - Código: E-07 - Objeto: Armadura - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_ARM_008
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-07 - Objeto: Armadura - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_008"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F2 - Código: E-07 - Objeto: Armadura - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_ARM_009
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-07 - Objeto: Armadura - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_009"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F3 - Código: E-07 - Objeto: Armadura - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_ARM_010
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-07 - Objeto: Armadura - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_010"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F4 - Código: E-07 - Objeto: Armadura - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_ARM_011
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-07 - Objeto: Armadura - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_011"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F5 - Código: E-07 - Objeto: Armadura - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_ARM_012
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-07 - Objeto: Armadura - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_012"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F6 - Código: E-07 - Objeto: Armadura - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_ARM_013
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-07 - Objeto: Armadura - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_013"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F7 - Código: E-07 - Objeto: Armadura - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_ARM_014
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_014"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F0 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"

    - Indivíduo:
        nome: Req_ARM_015
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_015"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F2 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"

    - Indivíduo:
        nome: Req_ARM_016
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_016"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F3 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"

    - Indivíduo:
        nome: Req_ARM_017
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_017"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F4 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"

    - Indivíduo:
        nome: Req_ARM_018
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_018"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F5 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"

    - Indivíduo:
        nome: Req_ARM_019
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_019"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F6 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"

    - Indivíduo:
        nome: Req_ARM_020
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_020"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F7 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"

    - Indivíduo:
        nome: Req_ARM_021
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-07 - Objeto: Armadura - Requisito: Atributo com regra textual - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "NominalDiameter"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_021"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F4 - Código: E-07 - Objeto: Armadura - Requisito: Atributo com regra textual - Verificação técnica."

    - Indivíduo:
        nome: Req_ARM_022
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-07 - Objeto: Armadura - Requisito: Atributo com regra textual - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "NominalDiameter"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_022"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F5 - Código: E-07 - Objeto: Armadura - Requisito: Atributo com regra textual - Verificação técnica."

    - Indivíduo:
        nome: Req_ARM_023
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-07 - Objeto: Armadura - Requisito: Atributo com regra textual - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "NominalDiameter"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_023"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F6 - Código: E-07 - Objeto: Armadura - Requisito: Atributo com regra textual - Verificação técnica."

    - Indivíduo:
        nome: Req_ARM_024
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_024"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F0 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"

    - Indivíduo:
        nome: Req_ARM_025
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_025"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F3 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"

    - Indivíduo:
        nome: Req_ARM_026
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_026"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F4 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"

    - Indivíduo:
        nome: Req_ARM_027
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_027"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F5 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"

    - Indivíduo:
        nome: Req_ARM_028
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_028"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F6 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"

    - Indivíduo:
        nome: Req_ARM_029
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_029"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F7 - Código: E-07 - Objeto: Armadura - Requisito: Atributo exigido"

    - Indivíduo:
        nome: Req_ARM_030
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-07 - Objeto: Armadura - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_030"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F5 - Código: E-07 - Objeto: Armadura - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "U-10"

    - Indivíduo:
        nome: Req_ARM_031
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-07 - Objeto: Armadura - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_031"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F6 - Código: E-07 - Objeto: Armadura - Requisito: Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "U-10"

    - Indivíduo:
        nome: Req_ARM_032
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-07 - Objeto: Armadura - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.06(\.[0-9]{2})*"
          ids.id: "BIM_BR - Req_ARM_032"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F0 - Código: E-07 - Objeto: Armadura - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          req.material: "[ CA-25 | CA-50 | CA-60 ]"

    - Indivíduo:
        nome: Req_ARM_033
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-07 - Objeto: Armadura - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.06(\.[0-9]{2})*"
          ids.id: "BIM_BR - Req_ARM_033"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F3 - Código: E-07 - Objeto: Armadura - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          req.material: "[ CA-25 | CA-50 | CA-60 ]"

    - Indivíduo:
        nome: Req_ARM_034
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-07 - Objeto: Armadura - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.06(\.[0-9]{2})*"
          ids.id: "BIM_BR - Req_ARM_034"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F4 - Código: E-07 - Objeto: Armadura - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          req.material: "[ CA-25 | CA-50 | CA-60 ]"

    - Indivíduo:
        nome: Req_ARM_035
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-07 - Objeto: Armadura - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.06(\.[0-9]{2})*"
          ids.id: "BIM_BR - Req_ARM_035"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F5 - Código: E-07 - Objeto: Armadura - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          req.material: "[ CA-25 | CA-50 | CA-60 ]"

    - Indivíduo:
        nome: Req_ARM_036
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-07 - Objeto: Armadura - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.06(\.[0-9]{2})*"
          ids.id: "BIM_BR - Req_ARM_036"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F6 - Código: E-07 - Objeto: Armadura - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          req.material: "[ CA-25 | CA-50 | CA-60 ]"

    - Indivíduo:
        nome: Req_ARM_037
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-07 - Objeto: Armadura - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.06(\.[0-9]{2})*"
          ids.id: "BIM_BR - Req_ARM_037"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F7 - Código: E-07 - Objeto: Armadura - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          req.material: "[ CA-25 | CA-50 | CA-60 ]"

    - Indivíduo:
        nome: Req_ARM_038
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-07 - Objeto: Armadura - Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_038"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F0 - Código: E-07 - Objeto: Armadura - Parte de Andar."

    - Indivíduo:
        nome: Req_ARM_039
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-07 - Objeto: Armadura - Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_039"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F2 - Código: E-07 - Objeto: Armadura - Parte de Andar."

    - Indivíduo:
        nome: Req_ARM_040
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-07 - Objeto: Armadura - Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_040"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F3 - Código: E-07 - Objeto: Armadura - Parte de Andar."

    - Indivíduo:
        nome: Req_ARM_041
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-07 - Objeto: Armadura - Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_041"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F4 - Código: E-07 - Objeto: Armadura - Parte de Andar."

    - Indivíduo:
        nome: Req_ARM_042
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-07 - Objeto: Armadura - Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_042"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F5 - Código: E-07 - Objeto: Armadura - Parte de Andar."

    - Indivíduo:
        nome: Req_ARM_043
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-07 - Objeto: Armadura - Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_043"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F6 - Código: E-07 - Objeto: Armadura - Parte de Andar."

    - Indivíduo:
        nome: Req_ARM_044
        classe: BR.E.Armadura
        Fatos:
          é.pertencente.a: "BR_Req_de_Armadura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-07 - Objeto: Armadura - Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "0"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_ARM_044"
          ids.nome: "Requisito de Armadura"
          req.instrução: "Em Fase: F7 - Código: E-07 - Objeto: Armadura - Parte de Andar."

    - Indivíduo:
        nome: BR_Req_de_Estaca
        classe: BR.Estrutura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          método.revit: "Especificacao_BR"
          ids.descrição: "Conteiner de especificação de Estacas estruturais do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Estaca"
          ids.nome: "Requisitos de Estaca"
          req.instrução: "Conteiner de especificação de Estacas estruturais do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: Req_EST_001
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-02 - Objeto: Estaca - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_001"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F3 - Código: E-02 - Objeto: Estaca - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"

    - Indivíduo:
        nome: Req_EST_002
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-02 - Objeto: Estaca - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_002"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F4 - Código: E-02 - Objeto: Estaca - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"

    - Indivíduo:
        nome: Req_EST_003
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_003"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"

    - Indivíduo:
        nome: Req_EST_004
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_004"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."

    - Indivíduo:
        nome: Req_EST_005
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_005"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"

    - Indivíduo:
        nome: Req_EST_006
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_006"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"

    - Indivíduo:
        nome: Req_EST_007
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_007"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.propriedade.nome: "null"

    - Indivíduo:
        nome: Req_EST_008
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_008"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"

    - Indivíduo:
        nome: Req_EST_009
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-02 - Objeto: Estaca - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_009"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F0 - Código: E-02 - Objeto: Estaca - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_EST_010
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_010"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F0 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_EST_011
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_011"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F0 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_EST_012
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-02 - Objeto: Estaca - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_012"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F2 - Código: E-02 - Objeto: Estaca - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_EST_013
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_013"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F2 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_EST_014
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-02 - Objeto: Estaca - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_014"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F3 - Código: E-02 - Objeto: Estaca - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_EST_015
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_015"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F3 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_EST_016
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_016"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F3 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_EST_017
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-02 - Objeto: Estaca - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_017"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F4 - Código: E-02 - Objeto: Estaca - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_EST_018
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_018"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F4 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_EST_019
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_019"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F4 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_EST_020
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_020"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_EST_021
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_021"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_EST_022
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_022"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_EST_023
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_023"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_EST_024
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_024"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_EST_025
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_025"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_EST_026
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-02 - Objeto: Estaca - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_026"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F7 - Código: E-02 - Objeto: Estaca - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_EST_027
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_027"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F7 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_EST_028
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_028"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F7 - Código: E-02 - Objeto: Estaca - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_EST_029
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-02 - Objeto: Estaca - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_EST_029"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F0 - Código: E-02 - Objeto: Estaca - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_EST_030
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-02 - Objeto: Estaca - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_EST_030"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F3 - Código: E-02 - Objeto: Estaca - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_EST_031
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-02 - Objeto: Estaca - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_EST_031"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F4 - Código: E-02 - Objeto: Estaca - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_EST_032
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_EST_032"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_EST_033
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_EST_033"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_EST_034
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-02 - Objeto: Estaca - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_EST_034"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F7 - Código: E-02 - Objeto: Estaca - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_EST_035
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-02 - Objeto: Estaca - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_035"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F0 - Código: E-02 - Objeto: Estaca - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_EST_036
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-02 - Objeto: Estaca - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_036"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F2 - Código: E-02 - Objeto: Estaca - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_EST_037
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-02 - Objeto: Estaca - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_037"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F3 - Código: E-02 - Objeto: Estaca - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_EST_038
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-02 - Objeto: Estaca - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_038"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F4 - Código: E-02 - Objeto: Estaca - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_EST_039
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_039"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_EST_040
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_040"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_EST_041
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-02 - Objeto: Estaca - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_041"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F7 - Código: E-02 - Objeto: Estaca - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_EST_042
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Pset_PileCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_042"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F3 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Pset_PileCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_PileCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_EST_043
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Pset_PileCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_043"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F4 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Pset_PileCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_PileCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_EST_044
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Pset_PileCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_044"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Pset_PileCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_PileCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_EST_045
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Pset_PileCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_045"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Pset_PileCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_PileCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_EST_046
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Qto_PileBaseQuantities.Length (IFCLENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_046"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F3 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Qto_PileBaseQuantities.Length (IFCLENGTHMEASURE)."
          req.pset: "Qto_PileBaseQuantities"
          req.propriedade.nome: "Length"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_EST_047
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Qto_PileBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_047"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F3 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Qto_PileBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          req.pset: "Qto_PileBaseQuantities"
          req.propriedade.nome: "CrossSectionArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_EST_048
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Qto_PileBaseQuantities.Length (IFCLENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_048"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F4 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Qto_PileBaseQuantities.Length (IFCLENGTHMEASURE)."
          req.pset: "Qto_PileBaseQuantities"
          req.propriedade.nome: "Length"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_EST_049
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Qto_PileBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_049"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F4 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Qto_PileBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          req.pset: "Qto_PileBaseQuantities"
          req.propriedade.nome: "CrossSectionArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_EST_050
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Qto_PileBaseQuantities.Length (IFCLENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_050"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Qto_PileBaseQuantities.Length (IFCLENGTHMEASURE)."
          req.pset: "Qto_PileBaseQuantities"
          req.propriedade.nome: "Length"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_EST_051
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Qto_PileBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_051"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F5 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Qto_PileBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          req.pset: "Qto_PileBaseQuantities"
          req.propriedade.nome: "CrossSectionArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_EST_052
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Qto_PileBaseQuantities.Length (IFCLENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_052"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Qto_PileBaseQuantities.Length (IFCLENGTHMEASURE)."
          req.pset: "Qto_PileBaseQuantities"
          req.propriedade.nome: "Length"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_EST_053
        classe: BR.E.Estaca
        Fatos:
          é.pertencente.a: "BR_Req_de_Estaca"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Qto_PileBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_EST_053"
          ids.nome: "Requisito de Estaca"
          req.instrução: "Em Fase: F6 - Código: E-02 - Objeto: Estaca - Requisito: Propriedade Qto_PileBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          req.pset: "Qto_PileBaseQuantities"
          req.propriedade.nome: "CrossSectionArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: BR_Req_de_Fundação
        classe: BR.Estrutura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          método.revit: "Especificacao_BR"
          ids.descrição: "Conteiner de especificação de Fundações diretas estruturais do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Fundação"
          ids.nome: "Requisitos de Fundação"
          req.instrução: "Conteiner de especificação de Fundações diretas estruturais do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: Req_FUN_001
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_001"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F3 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Código EAP"

    - Indivíduo:
        nome: Req_FUN_002
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_002"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F4 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Código EAP"

    - Indivíduo:
        nome: Req_FUN_003
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_003"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Código EAP"

    - Indivíduo:
        nome: Req_FUN_004
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_004"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.propriedade.nome: "null"

    - Indivíduo:
        nome: Req_FUN_005
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_005"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Data de Conclusao"

    - Indivíduo:
        nome: Req_FUN_006
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_006"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Codigo EAP"

    - Indivíduo:
        nome: Req_FUN_007
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_007"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Status de Execucao"

    - Indivíduo:
        nome: Req_FUN_008
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_008"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Data de Conclusao"

    - Indivíduo:
        nome: Req_FUN_009
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_009"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F0 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_FUN_010
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_010"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F0 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_FUN_011
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_011"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F0 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_FUN_012
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_012"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F2 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_FUN_013
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_013"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F2 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_FUN_014
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_014"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F3 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_FUN_015
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_015"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F3 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_FUN_016
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_016"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F3 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_FUN_017
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_017"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F4 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_FUN_018
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_018"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F4 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_FUN_019
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_019"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F4 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_FUN_020
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_020"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_FUN_021
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_021"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_FUN_022
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_022"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_FUN_023
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_023"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_FUN_024
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_024"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_FUN_025
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_025"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_FUN_026
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_026"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F7 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_FUN_027
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_027"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F7 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_FUN_028
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_028"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F7 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_FUN_029
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_FUN_029"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F0 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_FUN_030
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_FUN_030"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F3 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_FUN_031
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_FUN_031"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F4 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_FUN_032
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_FUN_032"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_FUN_033
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_FUN_033"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_FUN_034
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_FUN_034"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F7 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_FUN_035
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_035"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F0 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_FUN_036
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_036"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F2 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_FUN_037
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_037"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F3 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_FUN_038
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_038"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F4 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_FUN_039
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_039"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_FUN_040
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_040"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_FUN_041
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_041"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F7 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_FUN_042
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_042"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F3 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Presença de material; composição verificada na Verificação_T."
          req.material: "[ C20 | C25 | C30 | C35 | C40 | C45 | C50 ]"

    - Indivíduo:
        nome: Req_FUN_043
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_043"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F4 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Presença de material; composição verificada na Verificação_T."
          req.material: "[ C20 | C25 | C30 | C35 | C40 | C45 | C50 ]"

    - Indivíduo:
        nome: Req_FUN_044
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_044"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Presença de material; composição verificada na Verificação_T."
          req.material: "[ C20 | C25 | C30 | C35 | C40 | C45 | C50 ]"

    - Indivíduo:
        nome: Req_FUN_045
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_045"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Presença de material; composição verificada na Verificação_T."
          req.material: "[ C20 | C25 | C30 | C35 | C40 | C45 | C50 ]"

    - Indivíduo:
        nome: Req_FUN_046
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Propriedade Pset_FootingCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_046"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F3 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Propriedade Pset_FootingCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_FootingCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_FUN_047
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Propriedade Pset_FootingCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_047"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F4 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Propriedade Pset_FootingCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_FootingCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_FUN_048
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Propriedade Pset_FootingCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_048"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Propriedade Pset_FootingCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_FootingCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_FUN_049
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Propriedade Pset_FootingCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_049"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Propriedade Pset_FootingCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_FootingCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_FUN_050
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Propriedade Qto_FootingBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_050"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F3 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Propriedade Qto_FootingBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_FootingBaseQuantities"
          req.propriedade.nome: "GrossVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_FUN_051
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Propriedade Qto_FootingBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_051"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F4 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Propriedade Qto_FootingBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_FootingBaseQuantities"
          req.propriedade.nome: "GrossVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_FUN_052
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Propriedade Qto_FootingBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_052"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F5 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Propriedade Qto_FootingBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_FootingBaseQuantities"
          req.propriedade.nome: "GrossVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_FUN_053
        classe: BR.E.Fundação
        Fatos:
          é.pertencente.a: "BR_Req_de_Fundação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Propriedade Qto_FootingBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          ids.entidade.tipo: "[ PAD_FOOTING : STRIP_FOOTING : FOOTING_BEAM : PILE_CAP ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_FUN_053"
          ids.nome: "Requisito de Fundação"
          req.instrução: "Em Fase: F6 - Código: E-01 - Objeto: Fundação direta (sapata, bloco, radier) - Requisito: Propriedade Qto_FootingBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_FootingBaseQuantities"
          req.propriedade.nome: "GrossVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: BR_Req_de_Laje
        classe: BR.Estrutura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          método.revit: "Especificacao_BR"
          ids.descrição: "Conteiner de especificação de Lajes estruturais do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Laje"
          ids.nome: "Requisitos de Laje"
          req.instrução: "Conteiner de especificação de Lajes estruturais do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: Req_LAJ_001
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_001"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Código EAP"

    - Indivíduo:
        nome: Req_LAJ_002
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_002"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Código EAP"

    - Indivíduo:
        nome: Req_LAJ_003
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_003"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Código EAP"

    - Indivíduo:
        nome: Req_LAJ_004
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_004"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "Pset_BeamCommon.Span"

    - Indivíduo:
        nome: Req_LAJ_005
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_005"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "DataConclusao"

    - Indivíduo:
        nome: Req_LAJ_006
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_006"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Código EAP"

    - Indivíduo:
        nome: Req_LAJ_007
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_007"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."

    - Indivíduo:
        nome: Req_LAJ_008
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_008"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Data de Conclusao"

    - Indivíduo:
        nome: Req_LAJ_009
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-05 - Objeto: Laje - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_009"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F0 - Código: E-05 - Objeto: Laje - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_LAJ_010
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_010"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F0 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_LAJ_011
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_011"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F0 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_LAJ_012
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-05 - Objeto: Laje - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_012"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F2 - Código: E-05 - Objeto: Laje - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_LAJ_013
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_013"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F2 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_LAJ_014
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_014"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_LAJ_015
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_015"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_LAJ_016
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_016"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_LAJ_017
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_017"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_LAJ_018
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_018"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_LAJ_019
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_019"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_LAJ_020
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_020"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_LAJ_021
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_021"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_LAJ_022
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_022"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_LAJ_023
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_023"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_LAJ_024
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_024"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_LAJ_025
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_025"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_LAJ_026
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-05 - Objeto: Laje - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_026"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F7 - Código: E-05 - Objeto: Laje - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_LAJ_027
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_027"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F7 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_LAJ_028
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_028"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F7 - Código: E-05 - Objeto: Laje - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_LAJ_029
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-05 - Objeto: Laje - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_LAJ_029"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F0 - Código: E-05 - Objeto: Laje - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_LAJ_030
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_LAJ_030"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_LAJ_031
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_LAJ_031"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_LAJ_032
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_LAJ_032"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_LAJ_033
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_LAJ_033"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_LAJ_034
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-05 - Objeto: Laje - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_LAJ_034"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F7 - Código: E-05 - Objeto: Laje - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_LAJ_035
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-05 - Objeto: Laje - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_035"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F0 - Código: E-05 - Objeto: Laje - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_LAJ_036
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-05 - Objeto: Laje - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_036"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F2 - Código: E-05 - Objeto: Laje - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_LAJ_037
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_037"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_LAJ_038
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_038"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_LAJ_039
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_039"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_LAJ_040
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_040"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_LAJ_041
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-05 - Objeto: Laje - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_041"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F7 - Código: E-05 - Objeto: Laje - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_LAJ_042
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_042"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: Presença de material; composição verificada na Verificação_T."
          req.material: "[ C20 | C25 | C30 | C35 | C40 | C45 | C50 ]"

    - Indivíduo:
        nome: Req_LAJ_043
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_043"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: Presença de material; composição verificada na Verificação_T."
          req.material: "[ C20 | C25 | C30 | C35 | C40 | C45 | C50 ]"

    - Indivíduo:
        nome: Req_LAJ_044
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_044"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: Presença de material; composição verificada na Verificação_T."
          req.material: "[ C20 | C25 | C30 | C35 | C40 | C45 | C50 ]"

    - Indivíduo:
        nome: Req_LAJ_045
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_045"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: Presença de material; composição verificada na Verificação_T."
          req.material: "[ C20 | C25 | C30 | C35 | C40 | C45 | C50 ]"

    - Indivíduo:
        nome: Req_LAJ_046
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Pset_SlabCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_046"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Pset_SlabCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_SlabCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_LAJ_047
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Pset_SlabCommon.IsExternal (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_047"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Pset_SlabCommon.IsExternal (IFCBOOLEAN)."
          req.pset: "Pset_SlabCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "exigido"

    - Indivíduo:
        nome: Req_LAJ_048
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Pset_SlabCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_048"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Pset_SlabCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_SlabCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_LAJ_049
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Pset_SlabCommon.IsExternal (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_049"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Pset_SlabCommon.IsExternal (IFCBOOLEAN)."
          req.pset: "Pset_SlabCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "exigido"

    - Indivíduo:
        nome: Req_LAJ_050
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Pset_SlabCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_050"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Pset_SlabCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_SlabCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_LAJ_051
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Pset_SlabCommon.IsExternal (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_051"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Pset_SlabCommon.IsExternal (IFCBOOLEAN)."
          req.pset: "Pset_SlabCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "exigido"

    - Indivíduo:
        nome: Req_LAJ_052
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Pset_SlabCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_052"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Pset_SlabCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_SlabCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_LAJ_053
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Pset_SlabCommon.IsExternal (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_053"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Pset_SlabCommon.IsExternal (IFCBOOLEAN)."
          req.pset: "Pset_SlabCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "exigido"

    - Indivíduo:
        nome: Req_LAJ_054
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.NetArea (IFCAREAMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_054"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.NetArea (IFCAREAMEASURE)."
          req.pset: "Qto_SlabBaseQuantities"
          req.propriedade.nome: "NetArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_LAJ_055
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.Depth (IFCLENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_055"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.Depth (IFCLENGTHMEASURE)."
          req.pset: "Qto_SlabBaseQuantities"
          req.propriedade.nome: "Depth"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_LAJ_056
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_056"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F3 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_SlabBaseQuantities"
          req.propriedade.nome: "GrossVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_LAJ_057
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.NetArea (IFCAREAMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_057"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.NetArea (IFCAREAMEASURE)."
          req.pset: "Qto_SlabBaseQuantities"
          req.propriedade.nome: "NetArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_LAJ_058
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.Depth (IFCLENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_058"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.Depth (IFCLENGTHMEASURE)."
          req.pset: "Qto_SlabBaseQuantities"
          req.propriedade.nome: "Depth"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_LAJ_059
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_059"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F4 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_SlabBaseQuantities"
          req.propriedade.nome: "GrossVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_LAJ_060
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.NetArea (IFCAREAMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_060"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.NetArea (IFCAREAMEASURE)."
          req.pset: "Qto_SlabBaseQuantities"
          req.propriedade.nome: "NetArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_LAJ_061
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.Depth (IFCLENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_061"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.Depth (IFCLENGTHMEASURE)."
          req.pset: "Qto_SlabBaseQuantities"
          req.propriedade.nome: "Depth"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_LAJ_062
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_062"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F5 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_SlabBaseQuantities"
          req.propriedade.nome: "GrossVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_LAJ_063
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.NetArea (IFCAREAMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_063"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.NetArea (IFCAREAMEASURE)."
          req.pset: "Qto_SlabBaseQuantities"
          req.propriedade.nome: "NetArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_LAJ_064
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.Depth (IFCLENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_064"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.Depth (IFCLENGTHMEASURE)."
          req.pset: "Qto_SlabBaseQuantities"
          req.propriedade.nome: "Depth"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_LAJ_065
        classe: BR.E.Laje
        Fatos:
          é.pertencente.a: "BR_Req_de_Laje"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          ids.entidade.tipo: "[ FLOOR : ROOF : BASESLAB ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_LAJ_065"
          ids.nome: "Requisito de Laje"
          req.instrução: "Em Fase: F6 - Código: E-05 - Objeto: Laje - Requisito: Propriedade Qto_SlabBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_SlabBaseQuantities"
          req.propriedade.nome: "GrossVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: BR_Req_de_ParedeE
        classe: BR.Estrutura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          método.revit: "Especificacao_BR"
          ids.descrição: "Conteiner de especificação de Paredes estruturais do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_ParedeE"
          ids.nome: "Requisitos de Parede Estrutural"
          req.instrução: "Conteiner de especificação de Paredes estruturais do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: Req_PAE_001
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-06 - Objeto: Parede estrutural - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_001"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F3 - Código: E-06 - Objeto: Parede estrutural - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Código EAP"

    - Indivíduo:
        nome: Req_PAE_002
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-06 - Objeto: Parede estrutural - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_002"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F4 - Código: E-06 - Objeto: Parede estrutural - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Código EAP"

    - Indivíduo:
        nome: Req_PAE_003
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_003"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Código EAP"

    - Indivíduo:
        nome: Req_PAE_004
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_004"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."

    - Indivíduo:
        nome: Req_PAE_005
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_005"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Data de Conclusao"

    - Indivíduo:
        nome: Req_PAE_006
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_006"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Código EAP"

    - Indivíduo:
        nome: Req_PAE_007
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_007"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."

    - Indivíduo:
        nome: Req_PAE_008
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_008"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Data de Conclusao"

    - Indivíduo:
        nome: Req_PAE_009
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-06 - Objeto: Parede estrutural - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_009"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F0 - Código: E-06 - Objeto: Parede estrutural - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_PAE_010
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_010"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F0 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PAE_011
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_011"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F0 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PAE_012
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-06 - Objeto: Parede estrutural - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_012"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F2 - Código: E-06 - Objeto: Parede estrutural - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_PAE_013
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_013"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F2 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PAE_014
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-06 - Objeto: Parede estrutural - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_014"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F3 - Código: E-06 - Objeto: Parede estrutural - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_PAE_015
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_015"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F3 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PAE_016
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_016"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F3 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PAE_017
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-06 - Objeto: Parede estrutural - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_017"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F4 - Código: E-06 - Objeto: Parede estrutural - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_PAE_018
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_018"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F4 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PAE_019
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_019"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F4 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PAE_020
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_020"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_PAE_021
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_021"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PAE_022
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_022"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PAE_023
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_023"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_PAE_024
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_024"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PAE_025
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_025"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PAE_026
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-06 - Objeto: Parede estrutural - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_026"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F7 - Código: E-06 - Objeto: Parede estrutural - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_PAE_027
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_027"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F7 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PAE_028
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_028"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F7 - Código: E-06 - Objeto: Parede estrutural - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PAE_029
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-06 - Objeto: Parede estrutural - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_PAE_029"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F0 - Código: E-06 - Objeto: Parede estrutural - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_PAE_030
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-06 - Objeto: Parede estrutural - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_PAE_030"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F3 - Código: E-06 - Objeto: Parede estrutural - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_PAE_031
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-06 - Objeto: Parede estrutural - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_PAE_031"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F4 - Código: E-06 - Objeto: Parede estrutural - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_PAE_032
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_PAE_032"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_PAE_033
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_PAE_033"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_PAE_034
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-06 - Objeto: Parede estrutural - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_PAE_034"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F7 - Código: E-06 - Objeto: Parede estrutural - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_PAE_035
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-06 - Objeto: Parede estrutural - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_035"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F0 - Código: E-06 - Objeto: Parede estrutural - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_PAE_036
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-06 - Objeto: Parede estrutural - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_036"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F2 - Código: E-06 - Objeto: Parede estrutural - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_PAE_037
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-06 - Objeto: Parede estrutural - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_037"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F3 - Código: E-06 - Objeto: Parede estrutural - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_PAE_038
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-06 - Objeto: Parede estrutural - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_038"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F4 - Código: E-06 - Objeto: Parede estrutural - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_PAE_039
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_039"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_PAE_040
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_040"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_PAE_041
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-06 - Objeto: Parede estrutural - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_041"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F7 - Código: E-06 - Objeto: Parede estrutural - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_PAE_042
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-06 - Objeto: Parede estrutural - Requisito: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_042"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F3 - Código: E-06 - Objeto: Parede estrutural - Requisito: Presença de material; composição verificada na Verificação_T."
          req.material: "[ C20 | C25 | C30 | C35 | C40 | C45 | C50 ]"

    - Indivíduo:
        nome: Req_PAE_043
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-06 - Objeto: Parede estrutural - Requisito: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_043"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F4 - Código: E-06 - Objeto: Parede estrutural - Requisito: Presença de material; composição verificada na Verificação_T."
          req.material: "[ C20 | C25 | C30 | C35 | C40 | C45 | C50 ]"

    - Indivíduo:
        nome: Req_PAE_044
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_044"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: Presença de material; composição verificada na Verificação_T."
          req.material: "[ C20 | C25 | C30 | C35 | C40 | C45 | C50 ]"

    - Indivíduo:
        nome: Req_PAE_045
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_045"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: Presença de material; composição verificada na Verificação_T."
          req.material: "[ C20 | C25 | C30 | C35 | C40 | C45 | C50 ]"

    - Indivíduo:
        nome: Req_PAE_046
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-06 - Objeto: Parede estrutural - Requisito: Propriedade Pset_WallCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_046"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F3 - Código: E-06 - Objeto: Parede estrutural - Requisito: Propriedade Pset_WallCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_PAE_047
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-06 - Objeto: Parede estrutural - Requisito: Propriedade Pset_WallCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_047"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F4 - Código: E-06 - Objeto: Parede estrutural - Requisito: Propriedade Pset_WallCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_PAE_048
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: Propriedade Pset_WallCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_048"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: Propriedade Pset_WallCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_PAE_049
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: Propriedade Pset_WallCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_049"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: Propriedade Pset_WallCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_PAE_050
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-06 - Objeto: Parede estrutural - Requisito: Propriedade Qto_WallBaseQuantities.NetVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_050"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F3 - Código: E-06 - Objeto: Parede estrutural - Requisito: Propriedade Qto_WallBaseQuantities.NetVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "NetVolume"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_PAE_051
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-06 - Objeto: Parede estrutural - Requisito: Propriedade Qto_WallBaseQuantities.NetVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_051"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F4 - Código: E-06 - Objeto: Parede estrutural - Requisito: Propriedade Qto_WallBaseQuantities.NetVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "NetVolume"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_PAE_052
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: Propriedade Qto_WallBaseQuantities.NetVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_052"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F5 - Código: E-06 - Objeto: Parede estrutural - Requisito: Propriedade Qto_WallBaseQuantities.NetVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "NetVolume"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_PAE_053
        classe: BR.E.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_ParedeE"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: Propriedade Qto_WallBaseQuantities.NetVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD : SHEAR ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PAE_053"
          ids.nome: "Requisito de Parede Estrutural"
          req.instrução: "Em Fase: F6 - Código: E-06 - Objeto: Parede estrutural - Requisito: Propriedade Qto_WallBaseQuantities.NetVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "NetVolume"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: BR_Req_de_Pilar
        classe: BR.Estrutura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          método.revit: "Especificacao_BR"
          ids.descrição: "Conteiner de especificação de Pilares estruturais do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Pilar"
          ids.nome: "Requisitos de Pilar"
          req.instrução: "Conteiner de especificação de Pilares estruturais do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: Req_PIL_001
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_001"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Código EAP"

    - Indivíduo:
        nome: Req_PIL_002
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_002"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Código EAP"

    - Indivíduo:
        nome: Req_PIL_003
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_003"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Código EAP"

    - Indivíduo:
        nome: Req_PIL_004
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_004"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."

    - Indivíduo:
        nome: Req_PIL_005
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_005"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Data de Conclusao"

    - Indivíduo:
        nome: Req_PIL_006
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_006"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Código EAP"

    - Indivíduo:
        nome: Req_PIL_007
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_007"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."

    - Indivíduo:
        nome: Req_PIL_008
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_008"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Data de Conclusao"

    - Indivíduo:
        nome: Req_PIL_009
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-03 - Objeto: Pilar - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_009"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F0 - Código: E-03 - Objeto: Pilar - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_PIL_010
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_010"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F0 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PIL_011
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_011"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F0 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PIL_012
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-03 - Objeto: Pilar - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_012"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F2 - Código: E-03 - Objeto: Pilar - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_PIL_013
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_013"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F2 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PIL_014
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_014"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_PIL_015
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_015"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PIL_016
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_016"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PIL_017
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_017"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_PIL_018
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_018"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PIL_019
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_019"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PIL_020
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_020"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_PIL_021
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_021"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PIL_022
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_022"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PIL_023
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_023"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_PIL_024
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_024"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PIL_025
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_025"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PIL_026
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-03 - Objeto: Pilar - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_026"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F7 - Código: E-03 - Objeto: Pilar - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_PIL_027
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_027"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F7 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PIL_028
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_028"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F7 - Código: E-03 - Objeto: Pilar - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_PIL_029
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-03 - Objeto: Pilar - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_PIL_029"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F0 - Código: E-03 - Objeto: Pilar - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_PIL_030
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_PIL_030"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_PIL_031
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_PIL_031"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_PIL_032
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_PIL_032"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_PIL_033
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_PIL_033"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_PIL_034
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-03 - Objeto: Pilar - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_PIL_034"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F7 - Código: E-03 - Objeto: Pilar - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_PIL_035
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-03 - Objeto: Pilar - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_035"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F0 - Código: E-03 - Objeto: Pilar - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_PIL_036
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-03 - Objeto: Pilar - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_036"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F2 - Código: E-03 - Objeto: Pilar - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_PIL_037
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_037"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_PIL_038
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_038"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_PIL_039
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_039"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_PIL_040
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_040"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_PIL_041
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-03 - Objeto: Pilar - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_041"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F7 - Código: E-03 - Objeto: Pilar - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_PIL_042
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_042"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: Presença de material; composição verificada na Verificação_T."
          req.material: "[ C20 | C25 | C30 | C35 | C40 | C45 | C50 ]"

    - Indivíduo:
        nome: Req_PIL_043
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_043"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: Presença de material; composição verificada na Verificação_T."
          req.material: "[ C20 | C25 | C30 | C35 | C40 | C45 | C50 ]"

    - Indivíduo:
        nome: Req_PIL_044
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_044"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: Presença de material; composição verificada na Verificação_T."
          req.material: "[ C20 | C25 | C30 | C35 | C40 | C45 | C50 ]"

    - Indivíduo:
        nome: Req_PIL_045
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_045"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: Presença de material; composição verificada na Verificação_T."
          req.material: "[ C20 | C25 | C30 | C35 | C40 | C45 | C50 ]"

    - Indivíduo:
        nome: Req_PIL_046
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Pset_ColumnCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_046"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Pset_ColumnCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_ColumnCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_PIL_047
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Pset_ColumnCommon.IsExternal (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_047"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Pset_ColumnCommon.IsExternal (IFCBOOLEAN)."
          req.pset: "Pset_ColumnCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "exigido"

    - Indivíduo:
        nome: Req_PIL_048
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Pset_ColumnCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_048"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Pset_ColumnCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_ColumnCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_PIL_049
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Pset_ColumnCommon.IsExternal (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_049"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Pset_ColumnCommon.IsExternal (IFCBOOLEAN)."
          req.pset: "Pset_ColumnCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "exigido"

    - Indivíduo:
        nome: Req_PIL_050
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Pset_ColumnCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_050"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Pset_ColumnCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_ColumnCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_PIL_051
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Pset_ColumnCommon.IsExternal (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_051"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Pset_ColumnCommon.IsExternal (IFCBOOLEAN)."
          req.pset: "Pset_ColumnCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "exigido"

    - Indivíduo:
        nome: Req_PIL_052
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Pset_ColumnCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_052"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Pset_ColumnCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_ColumnCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_PIL_053
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Pset_ColumnCommon.IsExternal (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_053"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Pset_ColumnCommon.IsExternal (IFCBOOLEAN)."
          req.pset: "Pset_ColumnCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "exigido"

    - Indivíduo:
        nome: Req_PIL_054
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.Length (IFCLENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_054"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.Length (IFCLENGTHMEASURE)."
          req.pset: "Qto_ColumnBaseQuantities"
          req.propriedade.nome: "Length"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_PIL_055
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_055"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          req.pset: "Qto_ColumnBaseQuantities"
          req.propriedade.nome: "CrossSectionArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_PIL_056
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_056"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F3 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_ColumnBaseQuantities"
          req.propriedade.nome: "GrossVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_PIL_057
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.Length (IFCLENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_057"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.Length (IFCLENGTHMEASURE)."
          req.pset: "Qto_ColumnBaseQuantities"
          req.propriedade.nome: "Length"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_PIL_058
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_058"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          req.pset: "Qto_ColumnBaseQuantities"
          req.propriedade.nome: "CrossSectionArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_PIL_059
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_059"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F4 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_ColumnBaseQuantities"
          req.propriedade.nome: "GrossVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_PIL_060
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.Length (IFCLENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_060"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.Length (IFCLENGTHMEASURE)."
          req.pset: "Qto_ColumnBaseQuantities"
          req.propriedade.nome: "Length"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_PIL_061
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_061"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          req.pset: "Qto_ColumnBaseQuantities"
          req.propriedade.nome: "CrossSectionArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_PIL_062
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_062"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F5 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_ColumnBaseQuantities"
          req.propriedade.nome: "GrossVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_PIL_063
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.Length (IFCLENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_063"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.Length (IFCLENGTHMEASURE)."
          req.pset: "Qto_ColumnBaseQuantities"
          req.propriedade.nome: "Length"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_PIL_064
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_064"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          req.pset: "Qto_ColumnBaseQuantities"
          req.propriedade.nome: "CrossSectionArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_PIL_065
        classe: BR.E.Pilar
        Fatos:
          é.pertencente.a: "BR_Req_de_Pilar"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          ids.entidade.tipo: "[ COLUMN ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_PIL_065"
          ids.nome: "Requisito de Pilar"
          req.instrução: "Em Fase: F6 - Código: E-03 - Objeto: Pilar - Requisito: Propriedade Qto_ColumnBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_ColumnBaseQuantities"
          req.propriedade.nome: "GrossVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: BR_Req_de_Viga
        classe: BR.Estrutura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          método.revit: "Especificacao_BR"
          ids.descrição: "Conteiner de especificação de Vigas estruturais do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Viga"
          ids.nome: "Requisitos de Viga"
          req.instrução: "Conteiner de especificação de Vigas estruturais do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: Req_VIG_001
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_001"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Código EAP"

    - Indivíduo:
        nome: Req_VIG_002
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_002"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Código EAP"

    - Indivíduo:
        nome: Req_VIG_003
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_003"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Código EAP"

    - Indivíduo:
        nome: Req_VIG_004
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_004"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "Pset_BeamCommon.Span"

    - Indivíduo:
        nome: Req_VIG_005
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_005"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Data de Conclusao"

    - Indivíduo:
        nome: Req_VIG_006
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_006"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: EAP - Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Código EAP"

    - Indivíduo:
        nome: Req_VIG_007
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_007"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "Pset_BeamCommon.Span"

    - Indivíduo:
        nome: Req_VIG_008
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_008"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: CEX - Só com U-10 ativado (RQ-10.14); verificado pelo IDS complementar."
          req.pset: "CPset_EstruturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Data de Conclusao"

    - Indivíduo:
        nome: Req_VIG_009
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-04 - Objeto: Viga - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_009"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F0 - Código: E-04 - Objeto: Viga - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_VIG_010
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_010"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F0 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_VIG_011
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_011"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F0 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_VIG_012
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-04 - Objeto: Viga - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_012"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F2 - Código: E-04 - Objeto: Viga - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_VIG_013
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_013"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F2 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_VIG_014
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_014"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_VIG_015
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_015"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_VIG_016
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_016"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_VIG_017
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_017"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_VIG_018
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_018"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_VIG_019
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_019"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_VIG_020
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_020"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_VIG_021
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_021"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_VIG_022
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_022"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_VIG_023
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_023"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_VIG_024
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_024"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_VIG_025
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_025"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_VIG_026
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-04 - Objeto: Viga - Requisito: GlobalId exigido - Verificação técnica."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_026"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F7 - Código: E-04 - Objeto: Viga - Requisito: GlobalId exigido - Verificação técnica."

    - Indivíduo:
        nome: Req_VIG_027
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_027"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F7 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_VIG_028
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "exigido"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_028"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F7 - Código: E-04 - Objeto: Viga - Requisito: Atributo exigido."

    - Indivíduo:
        nome: Req_VIG_029
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-04 - Objeto: Viga - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_VIG_029"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F0 - Código: E-04 - Objeto: Viga - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_VIG_030
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_VIG_030"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_VIG_031
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_VIG_031"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_VIG_032
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_VIG_032"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_VIG_033
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_VIG_033"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_VIG_034
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-04 - Objeto: Viga - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT 3E"
          req.classificação.código: "Regex 3E\.12\.([0-9]{2})*"
          ids.id: "BIM_BR - Req_VIG_034"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F7 - Código: E-04 - Objeto: Viga - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando não houver no sistema (RQ-6.13).  Conferido pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_VIG_035
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: E-04 - Objeto: Viga - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_035"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F0 - Código: E-04 - Objeto: Viga - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_VIG_036
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: E-04 - Objeto: Viga - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_036"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F2 - Código: E-04 - Objeto: Viga - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_VIG_037
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_037"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_VIG_038
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_038"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_VIG_039
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_039"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_VIG_040
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_040"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_VIG_041
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: E-04 - Objeto: Viga - Requisito: Parte de Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          req.parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_041"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F7 - Código: E-04 - Objeto: Viga - Requisito: Parte de Andar."

    - Indivíduo:
        nome: Req_VIG_042
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_042"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: Presença de material; composição verificada na Verificação_T."
          req.material: "[ C20 | C25 | C30 | C35 | C40 | C45 | C50 ]"

    - Indivíduo:
        nome: Req_VIG_043
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_043"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: Presença de material; composição verificada na Verificação_T."
          req.material: "[ C20 | C25 | C30 | C35 | C40 | C45 | C50 ]"

    - Indivíduo:
        nome: Req_VIG_044
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_044"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: Presença de material; composição verificada na Verificação_T."
          req.material: "[ C20 | C25 | C30 | C35 | C40 | C45 | C50 ]"

    - Indivíduo:
        nome: Req_VIG_045
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_045"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: Presença de material; composição verificada na Verificação_T."
          req.material: "[ C20 | C25 | C30 | C35 | C40 | C45 | C50 ]"

    - Indivíduo:
        nome: Req_VIG_046
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Pset_BeamCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_046"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Pset_BeamCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_BeamCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_VIG_047
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Pset_BeamCommon.Span (IFCPOSITIVELENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_047"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Pset_BeamCommon.Span (IFCPOSITIVELENGTHMEASURE)."
          req.pset: "Pset_BeamCommon.Span"
          req.propriedade.nome: "Span"
          req.dado.tipo: "IFCPOSITIVELENGTHMEASURE"
          req.propriedade.valor: "null"

    - Indivíduo:
        nome: Req_VIG_048
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Pset_BeamCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_048"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Pset_BeamCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_BeamCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_VIG_049
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Pset_BeamCommon.Span (IFCPOSITIVELENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_049"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Pset_BeamCommon.Span (IFCPOSITIVELENGTHMEASURE)."
          req.pset: "Pset_BeamCommon.Span"
          req.propriedade.nome: "Span"
          req.dado.tipo: "IFCPOSITIVELENGTHMEASURE"
          req.propriedade.valor: "null"

    - Indivíduo:
        nome: Req_VIG_050
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Pset_BeamCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_050"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Pset_BeamCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_BeamCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_VIG_051
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Pset_BeamCommon.Span (IFCPOSITIVELENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_051"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Pset_BeamCommon.Span (IFCPOSITIVELENGTHMEASURE)."
          req.pset: "Pset_BeamCommon.Span"
          req.propriedade.nome: "Span"
          req.dado.tipo: "IFCPOSITIVELENGTHMEASURE"
          req.propriedade.valor: "null"

    - Indivíduo:
        nome: Req_VIG_052
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Pset_BeamCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_052"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Pset_BeamCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_BeamCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: Req_VIG_053
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Pset_BeamCommon.Span (IFCPOSITIVELENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_053"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Pset_BeamCommon.Span (IFCPOSITIVELENGTHMEASURE)."
          req.pset: "Pset_BeamCommon.Span"
          req.propriedade.nome: "Span"
          req.dado.tipo: "IFCPOSITIVELENGTHMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_VIG_054
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.Length (IFCLENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_054"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.Length (IFCLENGTHMEASURE)."
          req.pset: "Qto_BeamBaseQuantities"
          req.propriedade.nome: "Length"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_VIG_055
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_055"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          req.pset: "Qto_BeamBaseQuantities"
          req.propriedade.nome: "CrossSectionArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_VIG_056
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_056"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F3 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_BeamBaseQuantities"
          req.propriedade.nome: "GrossVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_VIG_057
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.Length (IFCLENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_057"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.Length (IFCLENGTHMEASURE)."
          req.pset: "Qto_BeamBaseQuantities"
          req.propriedade.nome: "Length"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_VIG_058
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_058"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          req.pset: "Qto_BeamBaseQuantities"
          req.propriedade.nome: "CrossSectionArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_VIG_059
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_059"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F4 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_BeamBaseQuantities"
          req.propriedade.nome: "GrossVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_VIG_060
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.Length (IFCLENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_060"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.Length (IFCLENGTHMEASURE)."
          req.pset: "Qto_BeamBaseQuantities"
          req.propriedade.nome: "Length"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_VIG_061
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_061"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          req.pset: "Qto_BeamBaseQuantities"
          req.propriedade.nome: "CrossSectionArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_VIG_062
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_062"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F5 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_BeamBaseQuantities"
          req.propriedade.nome: "GrossVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_VIG_063
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.Length (IFCLENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_063"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.Length (IFCLENGTHMEASURE)."
          req.pset: "Qto_BeamBaseQuantities"
          req.propriedade.nome: "Length"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_VIG_064
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_064"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.CrossSectionArea (IFCAREAMEASURE)."
          req.pset: "Qto_BeamBaseQuantities"
          req.propriedade.nome: "CrossSectionArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior a 0"

    - Indivíduo:
        nome: Req_VIG_065
        classe: BR.E.Viga
        Fatos:
          é.pertencente.a: "BR_Req_de_Viga"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          ids.entidade.tipo: "[ BEAM ]"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_VIG_065"
          ids.nome: "Requisito de Viga"
          req.instrução: "Em Fase: F6 - Código: E-04 - Objeto: Viga - Requisito: Propriedade Qto_BeamBaseQuantities.GrossVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_BeamBaseQuantities"
          req.propriedade.nome: "GrossVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "maior a 0"

---
