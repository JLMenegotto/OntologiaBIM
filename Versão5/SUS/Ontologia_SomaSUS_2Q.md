---
type: SomaSUS_2Q
título: Arquivo de consulta do tema SomaSUS_2Q
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 30/12/2026 15:15:38
---
```yaml

Ontologia:
  Informação:
          DataHora: "30/12/2026 15:04:27"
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

    - Classe: SUS.Robot
      Hierarquia:
        Niv1: Projeto
        Niv2: Do.SUS
        Niv3: De.Assistência.Médica
        Niv4: De.Equipamentos
      Definição:
        pt: "Equipamentos médicos robóticos usados nos hospitais do Sistema Único de Saúde do Brasil."
        es: "Equipo médico robótico utilizado en hospitales del Sistema Único de Salud de Brasil."
        en: "Robotic medical equipment used in hospitals of the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
        classe.ifc: "[ IfcMedicalDevice ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Equipamento
      Hierarquia:
        Niv1: Projeto
        Niv2: Do.SUS
        Niv3: De.Assistência.Médica
        Niv4: De.Equipamentos
      Definição:
        pt: "Equipamentos médicos convencionais usados nos hospitais do Sistema Único de Saúde do Brasil."
        es: "Equipo médico convencional utilizado en hospitales del Sistema Único de Salud de Brasil."
        en: "Conventional medical equipment used in hospitals of the Brazilian Unified Health System."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
        classe.ifc: "[ IfcMedicalDevice ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Dispositivo
      Hierarquia:
        Niv1: Projeto
        Niv2: Do.SUS
        Niv3: De.Assistência.Médica
        Niv4: De.Equipamentos
      Definição:
        pt: "Dispositivos médicos usados nos hospitais do Sistema Único de Saúde do Brasil."
        es: "Dispositivo médico utilizados en hospitales del Sistema Único de Salud de Brasil."
        en: "Medical devices used in hospitals of the Brazilian Unified Health System."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
        classe.ifc: "[ IfcMedicalDevice ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Instrumental
      Hierarquia:
        Niv1: Projeto
        Niv2: Do.SUS
        Niv3: De.Assistência.Médica
        Niv4: De.Equipamentos
      Definição:
        pt: "Instrumento médico usados nos hospitais do Sistema Único de Saúde do Brasil."
        es: "Instrumento médico utilizados en hospitales del Sistema Único de Salud de Brasil."
        en: "Medical instrument used in hospitals of the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
        classe.ifc: "[ IfcMedicalDevice ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Mobília.de.Saúde
      Hierarquia:
        Niv1: Projeto
        Niv2: Do.SUS
        Niv3: De.Assistência.Médica
        Niv4: De.Equipamentos
      Definição:
        pt: "Mobiliários médicos usados nos hospitais do Sistema Único de Saúde do Brasil."
        es: "Mobiliario médico utilizado en hospitales del Sistema Único de Salud de Brasil."
        en: "Medical furniture used in hospitals of the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurniture ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Mobília
      Hierarquia:
        Niv1: Projeto
        Niv2: Do.SUS
        Niv3: De.Assistência.Médica
        Niv4: De.Hotelaria
      Definição:
        pt: "Mobiliários médicos usados nos hospitais do Sistema Único de Saúde do Brasil."
        es: "Mobiliario médico utilizado en hospitales del Sistema Único de Salud de Brasil."
        en: "Medical furniture used in hospitals of the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurniture ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Rouparia
      Hierarquia:
        Niv1: Projeto
        Niv2: Do.SUS
        Niv3: De.Assistência.Médica
        Niv4: De.Hotelaria
      Definição:
        pt: "Ropa de cama usada em hospitais do Sistema Único de Saúde do Brasil."
        es: "Ropa de cama usada en hospitales del Sistema Único de Salud de Brasil."
        en: "Bed robe used in hospitals of the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurniture ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

    - Classe: SUS.Alimentação
      Hierarquia:
        Niv1: Projeto
        Niv2: Do.SUS
        Niv3: De.Assistência.Médica
        Niv4: De.Hotelaria
      Definição:
        pt: "Elementos para alimentação usados em hospitais do Sistema Único de Saúde do Brasil."
        es: "Elementos para alimentación usados en hospitales del Sistema Único de Salud de Brasil."
        en: "Elements for feeding used in hospitals of the Unified Health System of Brazil."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurniture ]"
      Códigos:
        código.abnt: "[ 2C.74 ]"

  Individuos:
    - Indivíduo:
        nome: BR_NACIONAL
        classe: De.Especificação.BR
        Fatos:
          descrição: "Conteiner principal da Especificação mínima de requisitos BIM para projetos da administração publica (Em desenvolvimento)."

    - Indivíduo:
        nome: Equipamentos.SUS
        classe: SomaSUS
        Fatos:
          descrição: "É um conteiner para a norma NBR 19.650 para alocar equipamentos do SUS"

    - Indivíduo:
        nome: Código.Disponível
        classe: SUS.Informação
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          descrição: "É um código disponível para classificar equipamentos ou mobiliários do SUS"

    - Indivíduo:
        nome: Roupa.Limpa
        classe: SUS.Rouparia
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          descrição: "Roupa limpa que pode ser utilizada para renovar a roupa de cama dos pacientes"

    - Indivíduo:
        nome: Roupa.Suja
        classe: SUS.Rouparia
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          descrição: "Roupa utilizada que deve ser destinada a limpeza"

    - Indivíduo:
        nome: Equip.Limpo
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          descrição: "Equipamento limpo que pode ser utilizado em atividades de atendimento médico hospitalar"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: Equip.Sujo
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          descrição: "Equipamento utilizado para transportar material contaminado para esterilização"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: Equipamento
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          descrição: "Equipamento do SUS"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: Med.Dispositivo
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          descrição: "É um dispositívo médico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: Med.Instrumento
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          descrição: "É um instrumento médico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: Med.Mobília
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          descrição: "É um mobiliário específico para uso de pacientes ou profissional de saúde"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: Hot.Mobília
        classe: SUS.Mobília
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          descrição: "É um mobiliário de uso geral em áreas não destinadas ao tratamento médico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: Alimentar
        classe: SUS.Alimentação
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          descrição: "É um elemento para uso de alimentação"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: DIS.PES
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          dispositivo.pessoal: "Dispositivo de uso pessoal para os pacientes"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: DIS.GER
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          dispositivo.geral: "Dispositivo inespecífico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.GER
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          equipamento.geral: "Equipamento de uso geral"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.ENE
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          equipamento.energético: "Equipamento energético"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.ANA
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          equipamento.médico: "Equipamento utilizado para realizar análise clinica"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.CLA
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          equipamento.médico: "Equipamento de esterilização como autoclaves"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.EXT
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          equipamento.médico: "Equipamento utilizado para realizar extrações para análise"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.FRE
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          equipamento.médico: "Equipamento tipo freezer utilizado para congelar ou manter amostras"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.GAS
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          equipamento.médico: "Equipamento utilizado para fluídos e gases"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.LAB
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          equipamento.médico: "Equipamento utilizado para realizar análise laboratórial"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.LUZ
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          equipamento.médico: "Equipamento utilizado para iluminar"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.MED
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          equipamento.médico: "Equipamento médico utilizado por diversas especialidades"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.MON
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          equipamento.médico: "Equipamento médico utilizado para monitorar funções corporais."
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.OBS
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          equipamento.médico: "Equipamento utilizado para observação direta sobre o corpo do paciente"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.CIR
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          equipamento.médico: "Equipamento utilizado com função cirúrgica"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.RAD
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          equipamento.médico: "Equipamento radiológico ou que precisem de isolamento especial para diversos tipos de raios"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: INS.ANA
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          instrumento.médico: "Instrumento utilizado para realizar análise clinica"

    - Indivíduo:
        nome: INS.CIR
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          instrumento.médico: "Instrumento utilizado utilizado com função cirúrgica"

    - Indivíduo:
        nome: INS.LAB
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          instrumento.médico: "Instrumento utilizado para realizar análise laboratórial"

    - Indivíduo:
        nome: INS.MED
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          instrumento.médico: "Instrumento médico utilizado por diversas especialidades"

    - Indivíduo:
        nome: MOB.HOT
        classe: SUS.Mobília
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          mobiliário.médico: "Mobiliário hospitalar de apóio ou elementos de hotelaria"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: MOB.BBO
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          mobiliário.médico: "Mobiliário hospitalar de biombos"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: MOB.CAD
        classe: SUS.Mobília
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          mobiliário.médico: "Mobiliário hospitalar de cadeiras gerais"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: MOB.INT
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          mobiliário.médico: "Mobiliário hospitalar de elementos para internação tipo camas ou berços"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: MOB.CIR
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          mobiliário.médico: "Mobiliário hospitalar de elementos com funcionalidade cirúrgica"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: MOB.CAR
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          mobiliário.médico: "Mobiliário hospitalar de carros de transporte para objetos tipo carros"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: MOB.EXA
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          mobiliário.médico: "Mobiliário hospitalar de elementos equipados para realizar exames"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: MOB.MAC
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          mobiliário.médico: "Mobiliário hospitalar de elementos de transporte para pacientes tipo macas"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: MOB.NAT
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          mobiliário.médico: "Mobiliário hospitalar de elementos para berçarios ou medicina Neonatal"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: MOB.NEC
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          mobiliário.médico: "Mobiliário hospitalar de elementos utilizados em necrotérios"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: MOB.REA
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          mobiliário.médico: "Mobiliário hospitalar de elementos especiais utilizados em reabilitação de pacientes"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.001
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.001"
          tema: "Amalgamadores"
          descrição: "Amalgamador"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Odontológico"
          local.hospitalar: "Consultórios odontológicos"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.002
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.002"
          tema: "Analisadores"
          descrição: "Analisador de ouvido médio"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico otológico"
          local.hospitalar: "Otorrinolaringologia"

    - Indivíduo:
        nome: EQU.003
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.003"
          tema: "Aparelhos"
          descrição: "Aparelho fotopolimerizador de resinas"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Odontológico"
          local.hospitalar: "Consultórios odontológicos"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.004
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.ANA"
          código: "EQU.004"
          tema: "Analisadores"
          descrição: "Analisador automático para hematologia"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.005
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.005"
          tema: "Aspiradores"
          descrição: "Aspirador portátil"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio clínico"
          local.hospitalar: "Ambulatórios"
          local.hospitalar: "Emergência"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.006
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.CLA"
          código: "EQU.006"
          tema: "Autoclaves"
          descrição: "Autoclave odontológica"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Esterilização odontológica"
          local.hospitalar: "Consultórios odontológicos"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.007
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "DIS.PES"
          é.equipamento.médico: "EQU.RAD"
          código: "EQU.007"
          tema: "Aventales"
          descrição: "Avental plumbífero"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Proteção radiológica"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Odontologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.008
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.008"
          tema: "Balanças"
          descrição: "Balança antropométrica"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Avaliação física"
          local.hospitalar: "Enfermagem"
          local.hospitalar: "Nutrição"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.009
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.009"
          tema: "Balanças"
          descrição: "Balança pediátrica e neonatal"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Pediátrico"
          função.hospitalar: "Neonatal"
          local.hospitalar: "UTI Neonatal"
          local.hospitalar: "Pediatria"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.010
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.BBO"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de internação"
          código: "EQU.010"
          tema: "Biombos"
          descrição: "Biombo"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio clínico"
          local.hospitalar: "Consultórios"
          local.hospitalar: "Enfermagem"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.011
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.BBO"
          é.pertencente.a: "Med.Mobília"
          é.equipamento.médico: "EQU.RAD"
          mobiliário.médico: "Móbiliário de internação"
          código: "EQU.011"
          tema: "Biombos"
          descrição: "Biombo plumbífero"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Proteção radiológica"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Odontologia"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.012
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.012"
          tema: "Braçadeiras"
          descrição: "Braçadeira de injeção"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Apoio clínico"
          local.hospitalar: "Coleta"
          local.hospitalar: "Enfermagem"

    - Indivíduo:
        nome: EQU.013
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.INT"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de internação"
          código: "EQU.013"
          tema: "Cadeiras"
          descrição: "Cadeira de rodas"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio à mobilidade"
          local.hospitalar: "Hospital"
          local.hospitalar: "Ambulatórios"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.014
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.EXA"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de exame"
          código: "EQU.014"
          tema: "Cadeiras"
          descrição: "Cadeira otorrinológica"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico otológico"
          local.hospitalar: "Otorrinolaringologia"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.015
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.EXA"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de exame"
          código: "EQU.015"
          tema: "Cadeiras"
          descrição: "Cadeira oftalmológica"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico oftalmológico"
          local.hospitalar: "Oftalmologia"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.016
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.016"
          tema: "Geladeiras"
          descrição: "Geladeira"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Armazenamento clínico"
          local.hospitalar: "Farmácia"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.017
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.017"
          tema: "Caixas"
          descrição: "Caixa térmica"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Transporte térmico"
          local.hospitalar: "Vacinas"
          local.hospitalar: "Coleta externa"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.018
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.INT"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de internação"
          código: "EQU.018"
          tema: "Camas"
          descrição: "Cama hospitalar Fawler com colchão"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio Hospitalar"
          local.hospitalar: "Enfermagem"
          local.hospitalar: "Internação"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.019
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de transporte medicinal"
          código: "EQU.019"
          tema: "Carros"
          descrição: "Carro de curativos"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio clínico"
          local.hospitalar: "Enfermagem"
          local.hospitalar: "Atendimento"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.020
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.020"
          tema: "Ceratômetros"
          descrição: "Ceratômetro"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico oftalmológico"
          local.hospitalar: "Oftalmologia"

    - Indivíduo:
        nome: EQU.021
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.021"
          tema: "Colunas"
          descrição: "Coluna oftalmológica"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio oftalmológico"
          local.hospitalar: "Oftalmologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.022
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.GAS"
          código: "EQU.022"
          tema: "Conjuntos"
          descrição: "Conjunto para nebulização contínua"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Tratamento respiratório"
          local.hospitalar: "Pneumologia"
          local.hospitalar: "Enfermagem"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.023
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.023"
          tema: "Conjuntos"
          descrição: "Conjunto odontológico"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Odontológico"
          local.hospitalar: "Consultórios odontológicos"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.024
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.dispositivo.pessoal: "DIS.PES"
          é.pertencente.a: "Med.Dispositivo"
          código: "EQU.024"
          tema: "Comadres"
          descrição: "Comadre"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio ao paciente"
          local.hospitalar: "Enfermagem"
          local.hospitalar: "Internação"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.025
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.025"
          tema: "Amnioscópios"
          descrição: "Amnioscópio"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico obstétrico"
          local.hospitalar: "Ginecologia"
          local.hospitalar: "Obstetrícia"

    - Indivíduo:
        nome: EQU.026
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.026"
          tema: "Capnógrafos"
          descrição: "Capnógrafo"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Monitoramento respiratório"
          local.hospitalar: "UTI"
          local.hospitalar: "Centro cirúrgico"

    - Indivíduo:
        nome: EQU.027
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.027"
          tema: "Dinamômetros"
          descrição: "Dinamômetro"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Avaliação muscular"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Reabilitação"

    - Indivíduo:
        nome: EQU.028
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.CIR"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.028"
          tema: "Bisturis"
          descrição: "Bisturi elétrico ambulatorial"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Cirúrgico ambulatorial"
          local.hospitalar: "Centro cirúrgico"
          local.hospitalar: "Ambulatórios"

    - Indivíduo:
        nome: EQU.029
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.GAS"
          código: "EQU.029"
          tema: "Umidificadores"
          descrição: "Umidificador aquecedor"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Tratamento respiratório"
          local.hospitalar: "UTI"
          local.hospitalar: "Pediatria"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.030
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.030"
          tema: "Escadas"
          descrição: "Escada com dois degraus"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio clínico"
          local.hospitalar: "Consultórios"
          local.hospitalar: "Exames"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.031
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.031"
          tema: "Esfigmomanômetros"
          descrição: "Esfigmomanômetro"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico clínico"
          local.hospitalar: "Consultórios"
          local.hospitalar: "Enfermagem"

    - Indivíduo:
        nome: EQU.032
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.032"
          tema: "Esfignomanômetros"
          descrição: "Esfignomanômetro de pedestal"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico clínico"
          local.hospitalar: "Consultórios"
          local.hospitalar: "Enfermagem"

    - Indivíduo:
        nome: EQU.033
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.033"
          tema: "Cubas"
          descrição: "Cuba em aço inox"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio clínico"
          local.hospitalar: "Centro cirúrgico"
          local.hospitalar: "Enfermagem"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.034
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.034"
          tema: "Espelhos"
          descrição: "Espelho frontal de ziegler"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico otológico"
          local.hospitalar: "Otorrinolaringologia"

    - Indivíduo:
        nome: EQU.035
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.035"
          tema: "Balanças"
          descrição: "Balança eletrônica de precisão"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.036
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.036"
          tema: "Estetoscópios"
          descrição: "Estetoscópio"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico clínico"
          local.hospitalar: "Consultórios"
          local.hospitalar: "Enfermagem"

    - Indivíduo:
        nome: EQU.037
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.037"
          tema: "Balcões"
          descrição: "Balcão térmico para alimentos"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio nutricional"
          local.hospitalar: "Refeitório hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.038
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.038"
          tema: "Baldes"
          descrição: "Balde a chute"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio clínico"
          local.hospitalar: "Enfermagem"
          local.hospitalar: "Limpeza"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.039
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.039"
          tema: "Estimuladores"
          descrição: "Estimulador transcutâneo"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Terapia física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Reabilitação"

    - Indivíduo:
        nome: EQU.040
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.040"
          tema: "Bebedouros"
          descrição: "Bebedouro"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio ao paciente"
          local.hospitalar: "Áreas comuns hospitalares"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.041
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.041"
          tema: "Glicosímetros"
          descrição: "Glicosímetro"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico laboratorial"
          local.hospitalar: "Enfermagem"
          local.hospitalar: "Diabetes"

    - Indivíduo:
        nome: EQU.042
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.042"
          tema: "Goniômetros"
          descrição: "Goniômetro plástico"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Avaliação física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Ortopedia"

    - Indivíduo:
        nome: EQU.043
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.043"
          tema: "Impressoras"
          descrição: "Impressora"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio administrativo"
          local.hospitalar: "Escritório"
          local.hospitalar: "Recepção"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.044
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.CIR"
          é.pertencente.a: "Med.Instrumento"
          instrumento.médico: "Dispositivo cirúrgico"
          código: "EQU.044"
          tema: "Instrumentaiss"
          descrição: "Instrumentais cirúrgicos – caixa básica"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Cirúrgico"
          local.hospitalar: "Centro cirúrgico"
          local.hospitalar: "Ambulatórios"

    - Indivíduo:
        nome: EQU.045
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.045"
          tema: "Lâmpadas"
          descrição: "Lâmpada de fenda"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico oftalmológico"
          local.hospitalar: "Oftalmologia"

    - Indivíduo:
        nome: EQU.046
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.046"
          tema: "Lanternas"
          descrição: "Lanterna clínica"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico clínico"
          local.hospitalar: "Consultórios"
          local.hospitalar: "Emergência"

    - Indivíduo:
        nome: EQU.047
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.047"
          tema: "Lensômetros"
          descrição: "Lensômetro"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico oftalmológico"
          local.hospitalar: "Oftalmologia"
          local.hospitalar: "Óptica"

    - Indivíduo:
        nome: EQU.048
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.048"
          tema: "Lupas"
          descrição: "Lupa binocular"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico clínico"
          local.hospitalar: "Dermatologia"
          local.hospitalar: "Odontologia"

    - Indivíduo:
        nome: EQU.049
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.MAC"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de transporte de pacientes"
          código: "EQU.049"
          tema: "Macas"
          descrição: "Maca para transporte"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Transporte Hospitalar"
          local.hospitalar: "Emergência"
          local.hospitalar: "Internação"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.050
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.NAT"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de internação Neonatal e berçarios"
          código: "EQU.050"
          tema: "Berços"
          descrição: "Berço hospitalar aquecido"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Pediátrico"
          função.hospitalar: "Neonatal"
          local.hospitalar: "UTI Neonatal"
          local.hospitalar: "Maternidade"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.051
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.051"
          tema: "Martelos"
          descrição: "Martelo de percussão"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico neurológico"
          local.hospitalar: "Neurologia"
          local.hospitalar: "Clínica geral"

    - Indivíduo:
        nome: EQU.052
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.EXA"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de exame"
          código: "EQU.052"
          tema: "Mesas"
          descrição: "Mesa para exames"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio clínico"
          local.hospitalar: "Consultórios"
          local.hospitalar: "Enfermagem"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.053
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CIR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário cirúrgico"
          código: "EQU.053"
          tema: "Mesas"
          descrição: "Mesa auxiliar para instrumental"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cirúrgico"
          local.hospitalar: "Centro cirúrgico"
          local.hospitalar: "Ambulatórios"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.054
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.054"
          tema: "Microcomputadores"
          descrição: "Microcomputador"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio administrativo"
          local.hospitalar: "Escritório"
          local.hospitalar: "Recepção"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.055
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.055"
          tema: "Microscópios"
          descrição: "Microscópio para otologia"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico otológico"
          local.hospitalar: "Otorrinolaringologia"

    - Indivíduo:
        nome: EQU.056
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.NAT"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de internação Neonatal e berçarios"
          código: "EQU.056"
          tema: "Berços"
          descrição: "Berço hospitalar com colchão"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Pediátrico"
          função.hospitalar: "Neonatal"
          local.hospitalar: "Maternidade"
          local.hospitalar: "Internação"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.057
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.057"
          tema: "Negatoscópios"
          descrição: "Negatoscópio"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico por imagem"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Consultórios"

    - Indivíduo:
        nome: EQU.058
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.058"
          tema: "Oftalmoscópios"
          descrição: "Oftalmoscópio binocular indireto"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico oftalmológico"
          local.hospitalar: "Oftalmologia"

    - Indivíduo:
        nome: EQU.059
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.059"
          tema: "Oftalmoscópios"
          descrição: "Oftalmoscópio"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico oftalmológico"
          local.hospitalar: "Oftalmologia"
          local.hospitalar: "Clínica geral"

    - Indivíduo:
        nome: EQU.060
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.CIR"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.060"
          tema: "Bisturis"
          descrição: "Bisturi elétrico"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Cirúrgico"
          local.hospitalar: "Centro cirúrgico"
          local.hospitalar: "Ambulatórios"

    - Indivíduo:
        nome: EQU.061
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.061"
          tema: "Otoscópios"
          descrição: "Otoscópio"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico otológico"
          local.hospitalar: "Otorrinolaringologia"
          local.hospitalar: "Clínica geral"

    - Indivíduo:
        nome: EQU.062
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.062"
          tema: "Oxímetros"
          descrição: "Oxímetro de pulso portátil"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Monitoramento respiratório"
          local.hospitalar: "UTI"
          local.hospitalar: "Emergência"
          local.hospitalar: "Enfermagem"

    - Indivíduo:
        nome: EQU.063
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.dispositivo.pessoal: "DIS.PES"
          é.pertencente.a: "Med.Dispositivo"
          código: "EQU.063"
          tema: "Papagaios"
          descrição: "Papagaio"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio ao paciente"
          local.hospitalar: "Enfermagem"
          local.hospitalar: "Internação"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.064
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.064"
          tema: "Projetores"
          descrição: "Projetor de optotipos"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico oftalmológico"
          local.hospitalar: "Oftalmologia"

    - Indivíduo:
        nome: EQU.065
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.065"
          tema: "Projetores"
          descrição: "Projetor multimídia"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio educacional"
          local.hospitalar: "Ensino e treinamento"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.066
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.066"
          tema: "Pupilômetros"
          descrição: "Pupilômetro digital"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico oftalmológico"
          local.hospitalar: "Oftalmologia"

    - Indivíduo:
        nome: EQU.067
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.RAD"
          código: "EQU.067"
          tema: "Aparelhos"
          descrição: "Aparelho de raio X odontológico"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico por imagem"
          local.hospitalar: "Odontologia"
          local.hospitalar: "Radiologia"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.068
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.LUZ"
          é.equipamento.médico: "EQU.CIR"
          código: "EQU.068"
          tema: "Refletores"
          descrição: "Refletor parabólico de luz fria"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Iluminação clínica"
          local.hospitalar: "Consultórios"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.069
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.069"
          tema: "Refratores"
          descrição: "Refrator de greens"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico oftalmológico"
          local.hospitalar: "Oftalmologia"

    - Indivíduo:
        nome: EQU.070
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.FRE"
          código: "EQU.070"
          tema: "Refrigeradores"
          descrição: "Refrigerador para vacinas"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Armazenamento térmico"
          local.hospitalar: "Sala de vacinas"
          local.hospitalar: "Farmácia"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.071
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.GAS"
          código: "EQU.071"
          tema: "Réguas"
          descrição: "Régua de gases"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Infraestrutura Hospitalar"
          local.hospitalar: "Leitos"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.072
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.072"
          tema: "Relógios"
          descrição: "Relógio de parede"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio clínico"
          local.hospitalar: "Consultórios"
          local.hospitalar: "Enfermagem"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.073
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.073"
          tema: "Retinoscópios"
          descrição: "Retinoscópio"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico oftalmológico"
          local.hospitalar: "Oftalmologia"

    - Indivíduo:
        nome: EQU.074
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "DIS.GER"
          código: "EQU.074"
          tema: "Retroprojetores"
          descrição: "Retroprojetor"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio educacional"
          local.hospitalar: "Ensino e treinamento"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.075
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "DIS.GER"
          código: "EQU.075"
          tema: "Suportes"
          descrição: "Suporte de hamper"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio logístico"
          local.hospitalar: "Enfermagem"
          local.hospitalar: "Lavanderia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.076
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.INT"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de internação"
          código: "EQU.076"
          tema: "Suportes"
          descrição: "Suporte de soro de chão"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio clínico"
          local.hospitalar: "Enfermagem"
          local.hospitalar: "Internação"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.077
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.077"
          tema: "Telas"
          descrição: "Tela de projeção"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio educacional"
          local.hospitalar: "Ensino e treinamento"
          local.hospitalar: "Apresentações"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.078
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.078"
          tema: "Televisores"
          descrição: "Televisor"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio ao paciente"
          local.hospitalar: "Leitos"
          local.hospitalar: "Salas de espera"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.079
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.079"
          tema: "Tonômetros"
          descrição: "Tonômetro de aplanação"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico oftalmológico"
          local.hospitalar: "Oftalmologia"

    - Indivíduo:
        nome: EQU.080
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.080"
          tema: "Ventilômetros"
          descrição: "Ventilômetro"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Avaliação respiratória"
          local.hospitalar: "Pneumologia"
          local.hospitalar: "Fisioterapia"

    - Indivíduo:
        nome: EQU.081
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.081"
          tema: "Videocassetes"
          descrição: "Videocassete"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio educacional"
          local.hospitalar: "Ensino e treinamento"
          local.hospitalar: "Arquivo audiovisual"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.082
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.082"
          tema: "Bombas"
          descrição: "Bomba de infusão"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia intravenosa"
          local.hospitalar: "UTI"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.083
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.EXA"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de exame"
          código: "EQU.083"
          tema: "Mesas"
          descrição: "Mesa auxiliar"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio clínico"
          local.hospitalar: "Consultórios"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.084
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.NAT"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de internação Neonatal e berçarios"
          código: "EQU.084"
          tema: "Camas"
          descrição: "Cama hospitalar infantil com colchão"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Pediátrico"
          função.hospitalar: "Internação"
          local.hospitalar: "Pediatria"
          local.hospitalar: "Internação"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.085
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.085"
          tema: "Cardioveresores"
          descrição: "Cardioversor"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Emergência"
          função.hospitalar: "Terapia"
          local.hospitalar: "UTI"
          local.hospitalar: "Pronto-socorro"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.086
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de transporte de hotelaria"
          código: "EQU.086"
          tema: "Carros"
          descrição: "Carro porta talheres e bandeja"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio nutricional"
          local.hospitalar: "Refeitório hospitalar"
          local.hospitalar: "Nutrição"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.087
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de transporte medicinal"
          código: "EQU.087"
          tema: "Carros"
          descrição: "Carro de anestesia"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio anestésico"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.088
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de transporte medicinal"
          código: "EQU.088"
          tema: "Carros"
          descrição: "Carro de emergência"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio emergencial"
          local.hospitalar: "UTI"
          local.hospitalar: "Pronto-socorro"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.089
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.HOT"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de apóio ou de hoteleria"
          código: "EQU.089"
          tema: "Rampas"
          descrição: "Rampa com degraus"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Reabilitação física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Acessibilidade"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.090
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.HOT"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de apóio ou de hoteleria"
          código: "EQU.090"
          tema: "Balcões"
          descrição: "Balcão refrigerado para alimentos"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Armazenamento térmico"
          local.hospitalar: "Nutrição"
          local.hospitalar: "Refeitório"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.091
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.091"
          tema: "Colares"
          descrição: "Colar cervical philadelphia"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Imobilização ortopédica"
          local.hospitalar: "Emergência"
          local.hospitalar: "Ortopedia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.092
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.092"
          tema: "Desfibriladores"
          descrição: "Desfibrilador"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Emergência"
          função.hospitalar: "Terapia"
          local.hospitalar: "UTI"
          local.hospitalar: "Pronto-socorro"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.093
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.093"
          tema: "Detectores"
          descrição: "Detector de batimentos cardíacos fetais"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico obstétrico"
          local.hospitalar: "Obstetrícia"
          local.hospitalar: "Maternidade"

    - Indivíduo:
        nome: EQU.094
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.094"
          tema: "Eletrocardiógrafos"
          descrição: "Eletrocardiógrafo"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico cardiológico"
          local.hospitalar: "Cardiologia"
          local.hospitalar: "Clínica geral"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.095
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.HOT"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de apóio ou de hoteleria"
          código: "EQU.095"
          tema: "Mesas"
          descrição: "Mesa para refeição"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio ao paciente"
          local.hospitalar: "Internação"
          local.hospitalar: "Enfermagem"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.096
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.096"
          tema: "Balanças"
          descrição: "Balança analítica"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.097
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.097"
          tema: "Estetoscópios"
          descrição: "Estetoscópio de pinard"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico obstétrico"
          local.hospitalar: "Obstetrícia"
          local.hospitalar: "Maternidade"

    - Indivíduo:
        nome: EQU.098
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.CIR"
          é.equipamento.médico: "EQU.LUZ"
          equipamento.médico: "Equipamento cirúrgico"
          código: "EQU.098"
          tema: "Focos"
          descrição: "Foco cirúrgico fixo"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Iluminação cirúrgica"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.099
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.CIR"
          é.equipamento.médico: "EQU.LUZ"
          equipamento.médico: "Equipamento cirúrgico"
          código: "EQU.099"
          tema: "Focos"
          descrição: "Foco cirúrgico móvel"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Iluminação cirúrgica"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.100
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.100"
          tema: "Unidades"
          descrição: "Unidade de fototerapia"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Tratamento Neonatal"
          local.hospitalar: "UTI Neonatal"
          local.hospitalar: "Pediatria"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.101
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.NAT"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de internação Neonatal e berçarios"
          código: "EQU.101"
          tema: "Incubadoras"
          descrição: "Incubadora"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Pediátrico"
          função.hospitalar: "Neonatal"
          local.hospitalar: "UTI Neonatal"
          local.hospitalar: "Maternidade"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.102
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.NAT"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de internação Neonatal e berçarios"
          código: "EQU.102"
          tema: "Incubadoras"
          descrição: "Incubadora de transporte"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Transporte Neonatal"
          local.hospitalar: "UTI"
          local.hospitalar: "Maternidade"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.103
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.103"
          tema: "Laringos"
          descrição: "Laringoscópio"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico respiratório"
          local.hospitalar: "Emergência"
          local.hospitalar: "Centro cirúrgico"

    - Indivíduo:
        nome: EQU.104
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.104"
          tema: "Agitadores"
          descrição: "Agitador magnético com aquecimento"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.105
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.105"
          tema: "Maletass"
          descrição: "Maletas de vias aéreas"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Emergência"
          função.hospitalar: "Terapia"
          local.hospitalar: "UTI"
          local.hospitalar: "Ambulância"

    - Indivíduo:
        nome: EQU.106
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.EXA"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de exame"
          código: "EQU.106"
          tema: "Mesas"
          descrição: "Mesa antropométrica"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Avaliação física"
          local.hospitalar: "Nutrição"
          local.hospitalar: "Pediatria"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.107
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CIR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário cirúrgico"
          código: "EQU.107"
          tema: "Mesas"
          descrição: "Mesa cirúrgica"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Cirúrgico"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.108
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CIR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário cirúrgico"
          código: "EQU.108"
          tema: "Mesas"
          descrição: "Mesa de Mayo"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cirúrgico"
          local.hospitalar: "Centro cirúrgico"
          local.hospitalar: "Ambulatórios"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.109
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.EXA"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de exame"
          código: "EQU.109"
          tema: "Mesas"
          descrição: "Mesa ginecológica"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico ginecológico"
          local.hospitalar: "Ginecologia"
          local.hospitalar: "Obstetrícia"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.110
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.110"
          tema: "Bombas"
          descrição: "Bomba de infusão de seringa"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia intravenosa"
          local.hospitalar: "UTI"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.111
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.EXA"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de exame"
          código: "EQU.111"
          tema: "Cadeiras"
          descrição: "Cadeira para coleta com braçadeira acoplada"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio clínico"
          local.hospitalar: "Laboratório clínico"
          local.hospitalar: "Coleta"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.112
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.MON"
          código: "EQU.112"
          tema: "Monitores"
          descrição: "Monitor de pressão arterial não invasiva"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Monitoramento clínico"
          local.hospitalar: "UTI"
          local.hospitalar: "Enfermagem"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.113
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.MON"
          código: "EQU.113"
          tema: "Monitores"
          descrição: "Monitor de pressão intracraniana PIC"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Monitoramento neurológico"
          local.hospitalar: "UTI"
          local.hospitalar: "Neurocirurgia"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.114
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.MON"
          código: "EQU.114"
          tema: "Monitores"
          descrição: "Monitor multiparâmetros"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Monitoramento clínico"
          local.hospitalar: "UTI"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.115
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.MON"
          código: "EQU.115"
          tema: "Monitores"
          descrição: "Monitor cardíaco"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Monitoramento cardíaco"
          local.hospitalar: "UTI"
          local.hospitalar: "Cardiologia"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.116
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.MON"
          código: "EQU.116"
          tema: "Monitores"
          descrição: "Monitor multiparâmetro com capnografia"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Monitoramento respiratório"
          local.hospitalar: "UTI"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.117
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.117"
          tema: "Otos"
          descrição: "Oto oftalmoscópio"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico clínico"
          local.hospitalar: "Clínica geral"
          local.hospitalar: "Otorrino"

    - Indivíduo:
        nome: EQU.118
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.118"
          tema: "Oxicapnógrafos"
          descrição: "Oxicapnógrafo"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Monitoramento respiratório"
          local.hospitalar: "UTI"
          local.hospitalar: "Emergência"

    - Indivíduo:
        nome: EQU.119
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.GAS"
          código: "EQU.119"
          tema: "Geradores"
          descrição: "Gerador de ozônio"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia complementar"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Odontologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.120
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.MAC"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de transporte de pacientes"
          código: "EQU.120"
          tema: "Macas"
          descrição: "Maca de Morgani"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Transporte Hospitalar"
          local.hospitalar: "Necrotério"
          local.hospitalar: "Emergência"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.121
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.121"
          tema: "Ressuscitadores"
          descrição: "Ressuscitador manual"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Emergência"
          função.hospitalar: "Terapia"
          local.hospitalar: "UTI Neonatal"
          local.hospitalar: "Ambulância"

    - Indivíduo:
        nome: EQU.122
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.dispositivo.pessoal: "DIS.PES"
          é.pertencente.a: "Med.Dispositivo"
          código: "EQU.122"
          tema: "Escarradeiras"
          descrição: "Escarradeira"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio clínico"
          local.hospitalar: "Enfermagem"
          local.hospitalar: "Internação"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.123
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.CIR"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.123"
          tema: "Serras"
          descrição: "Serra elétrica para cortar gesso"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Ortopédico"
          função.hospitalar: "Cirúrgico"
          local.hospitalar: "Ortopedia"
          local.hospitalar: "Centro cirúrgico"

    - Indivíduo:
        nome: EQU.124
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.124"
          tema: "Caldeiras"
          descrição: "Caldeira"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Esterilização"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Esterilização"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.125
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de transporte medicinal"
          código: "EQU.125"
          tema: "Carros"
          descrição: "Carro para transporte de material"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio logístico"
          local.hospitalar: "Enfermagem"
          local.hospitalar: "Almoxarifado"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.126
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.126"
          tema: "Termômetros"
          descrição: "Termômetro clínico"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico clínico"
          local.hospitalar: "Enfermagem"
          local.hospitalar: "Consultórios"

    - Indivíduo:
        nome: EQU.127
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.GAS"
          código: "EQU.127"
          tema: "Umidificadores"
          descrição: "Umidificador de O"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Tratamento respiratório"
          local.hospitalar: "UTI"
          local.hospitalar: "Pediatria"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.128
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.128"
          tema: "Unidades"
          descrição: "Unidade de cuidados intensivos"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Infraestrutura Hospitalar"
          local.hospitalar: "UTI"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.129
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.GAS"
          código: "EQU.129"
          tema: "Ventiladores"
          descrição: "Ventilador pulmonar"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia respiratória"
          local.hospitalar: "UTI"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.130
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.LAB"
          código: "EQU.130"
          tema: "Lavadoras"
          descrição: "Lavadora automática de pipetas"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.131
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.131"
          tema: "Estufas"
          descrição: "Estufa de secagem"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.132
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.CLA"
          código: "EQU.132"
          tema: "Autoclaves"
          descrição: "Autoclave vertical"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Esterilização"
          local.hospitalar: "Esterilização"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.133
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.133"
          tema: "Banhos"
          descrição: "Banho Maria sorológico"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.134
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.134"
          tema: "Centrífugas"
          descrição: "Centrífuga de mesa"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.135
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.135"
          tema: "Centrífugas"
          descrição: "Centrífuga de micro hematócrito"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.136
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.136"
          tema: "Citocentrífugas"
          descrição: "Citocentrífuga"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.137
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.MON"
          código: "EQU.137"
          tema: "Monitores"
          descrição: "Monitor de coagulação ativada TCA"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Hematologia"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.138
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.138"
          tema: "Contadores"
          descrição: "Contador de células sanguíneas"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Hematologia"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.139
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.ANA"
          código: "EQU.139"
          tema: "Analisadores"
          descrição: "Analisador para imunoensaio com fluorescência"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Imunologia"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.140
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.ANA"
          código: "EQU.140"
          tema: "Espectrofotômetros"
          descrição: "Espectrofotômetro"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Bioquímica"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.141
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.141"
          tema: "Estufas"
          descrição: "Estufa de CO"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Microbiologia"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.142
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.142"
          tema: "Estufas"
          descrição: "Estufa bacteriológica"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Microbiologia"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.143
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.FRE"
          código: "EQU.143"
          tema: "Freezeres"
          descrição: "Freezer científico vertical"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Armazenamento laboratorial"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.144
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.LAB"
          código: "EQU.144"
          tema: "Homogeneizadores"
          descrição: "Homogeneizador de sangue"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Hematologia"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.145
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.145"
          tema: "Microscópios"
          descrição: "Microscópio biológico binocular"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico laboratorial"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.146
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.146"
          tema: "Bombas"
          descrição: "Bomba de vácuo e ar comprimido"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Laboratório clínico"
          local.hospitalar: "Esterilização"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.147
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.147"
          tema: "Trombos"
          descrição: "Trombo elastógrafo"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Hematologia"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.148
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.ANA"
          é.equipamento.médico: "EQU.GAS"
          código: "EQU.148"
          tema: "Analisadores"
          descrição: "Analisador de gases sanguíneos"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Bioquímica"
          local.hospitalar: "UTI"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.149
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.149"
          tema: "Microscópios"
          descrição: "Microscópio biológico invertido"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico laboratorial"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.150
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.150"
          tema: "Microscópios"
          descrição: "Microscópio para pesquisa em fotomicrografia"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Pesquisa"
          função.hospitalar: "Diagnóstico"
          local.hospitalar: "Ensino e treinamento"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.151
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.ANA"
          código: "EQU.151"
          tema: "Osmômetros"
          descrição: "Osmômetro"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Bioquímica"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.152
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.152"
          tema: "Refratômetros"
          descrição: "Refratômetro"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Bioquímica"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.153
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.153"
          tema: "Marcapassos"
          descrição: "Marcapasso cardíaco externo"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia cardíaca"
          local.hospitalar: "UTI"
          local.hospitalar: "Cardiologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.154
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.154"
          tema: "Máscaras"
          descrição: "Máscara de venturi"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Terapia respiratória"
          local.hospitalar: "UTI"
          local.hospitalar: "Enfermagem"

    - Indivíduo:
        nome: EQU.155
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.155"
          tema: "Banhos"
          descrição: "Banho Maria"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.156
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.156"
          tema: "Destiladores"
          descrição: "Destilador de água"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio laboratorial"
          local.hospitalar: "Laboratório clínico"
          local.hospitalar: "Esterilização"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.157
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.157"
          tema: "Bandejas"
          descrição: "Bandeja para instrumentais"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cirúrgico"
          local.hospitalar: "Centro cirúrgico"
          local.hospitalar: "Enfermagem"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.158
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.158"
          tema: "Conjuntos"
          descrição: "Conjunto CPAP nasal"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia respiratória"
          local.hospitalar: "UTI"
          local.hospitalar: "Pneumologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.159
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.MAC"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de transporte de pacientes"
          código: "EQU.159"
          tema: "Macas"
          descrição: "Maca hospitalar de transporte com cilindro de O"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Transporte Hospitalar"
          local.hospitalar: "UTI"
          local.hospitalar: "Emergência"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.160
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.160"
          tema: "Hemodinâmicas"
          descrição: "Hemodinâmica"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico cardiovascular"
          local.hospitalar: "Cardiologia"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.161
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.CLA"
          código: "EQU.161"
          tema: "Autoclaves"
          descrição: "Autoclave a óxido de etileno"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Esterilização avançada"
          local.hospitalar: "Esterilização"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.162
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.162"
          tema: "Bebês"
          descrição: "Bebê conforto"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Transporte Neonatal"
          local.hospitalar: "Maternidade"
          local.hospitalar: "Ambulância"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.163
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.163"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.164
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.HOT"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de apóio ou de hoteleria"
          código: "EQU.164"
          tema: "Divãs"
          descrição: "Divã clínico"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio clínico"
          local.hospitalar: "Consultórios"
          local.hospitalar: "Exames"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.165
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.165"
          tema: "Eletromiógrafos"
          descrição: "Eletromiógrafo"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico neuromuscular"
          local.hospitalar: "Neurologia"
          local.hospitalar: "Fisioterapia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.166
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.ANA"
          código: "EQU.166"
          tema: "Cicloergômetros"
          descrição: "Cicloergômetro"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Avaliação física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Reabilitação"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.167
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.167"
          tema: "Bacias"
          descrição: "Bacia inox"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio clínico"
          local.hospitalar: "Enfermagem"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.168
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.168"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.169
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.dispositivo.pessoal: "DIS.PES"
          é.pertencente.a: "Med.Dispositivo"
          código: "EQU.169"
          tema: "Jarras"
          descrição: "Jarra inox"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio clínico"
          local.hospitalar: "Enfermagem"
          local.hospitalar: "Nutrição"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.170
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.170"
          tema: "Esteiras"
          descrição: "Esteira ergométrica"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Avaliação cardiovascular"
          local.hospitalar: "Cardiologia"
          local.hospitalar: "Fisioterapia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.171
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.GAS"
          código: "EQU.171"
          tema: "Centrais"
          descrição: "Central de gases medicinais"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Infraestrutura Hospitalar"
          local.hospitalar: "UTI"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.172
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.172"
          tema: "Audiômetros"
          descrição: "Audiômetro"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico auditivo"
          local.hospitalar: "Otorrinolaringologia"

    - Indivíduo:
        nome: EQU.173
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.173"
          tema: "Audiômetros"
          descrição: "Audiômetro automático de Békésy"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico auditivo"
          local.hospitalar: "Otorrinolaringologia"

    - Indivíduo:
        nome: EQU.174
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.GAS"
          código: "EQU.174"
          tema: "Centrais"
          descrição: "Central de gases, cilindros"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Infraestrutura Hospitalar"
          local.hospitalar: "UTI"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.175
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.175"
          tema: "Microscópios"
          descrição: "Microscópio trinocular com imunofluorescência"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico laboratorial"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.176
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.176"
          tema: "Eletrococleógrafos"
          descrição: "Eletrococleógrafo"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico auditivo"
          local.hospitalar: "Otorrinolaringologia"

    - Indivíduo:
        nome: EQU.177
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.177"
          tema: "Gravadores"
          descrição: "Gravador de voz portátil"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio educacional"
          função.hospitalar: "Clínico"
          local.hospitalar: "Ensino e treinamento"
          local.hospitalar: "Pesquisa"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.178
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.178"
          tema: "Audiômetros"
          descrição: "Audiômetro de tronco cerebral"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico auditivo"
          local.hospitalar: "Otorrinolaringologia"
          local.hospitalar: "Neurologia"

    - Indivíduo:
        nome: EQU.179
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.EXA"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de exame"
          código: "EQU.179"
          tema: "Cadeiras"
          descrição: "Cadeira pendular otoneurológica"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico vestibular"
          local.hospitalar: "Otoneurologia"
          local.hospitalar: "Fisioterapia"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.180
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.EXA"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de exame"
          código: "EQU.180"
          tema: "Cadeiras"
          descrição: "Cadeira rotatória tipo gyrus nistagmógrafo"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico vestibular"
          local.hospitalar: "Otoneurologia"
          local.hospitalar: "Fisioterapia"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.181
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.181"
          tema: "Tambores"
          descrição: "Tambor giratório de Bárány"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico vestibular"
          local.hospitalar: "Otoneurologia"
          local.hospitalar: "Fisioterapia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.182
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.GAS"
          código: "EQU.182"
          tema: "Centrais"
          descrição: "Central de óxido nitroso"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Infraestrutura Hospitalar"
          local.hospitalar: "Centro cirúrgico"
          local.hospitalar: "Odontologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.183
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GAS"
          código: "EQU.183"
          tema: "Centrais"
          descrição: "Central concentradora de oxigênio"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Infraestrutura Hospitalar"
          local.hospitalar: "UTI"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.184
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.CIR"
          código: "EQU.184"
          tema: "Irrigadores"
          descrição: "Irrigador termoelétrico"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          função.hospitalar: "Cirúrgico"
          local.hospitalar: "Centro cirúrgico"
          local.hospitalar: "Urologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.185
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.185"
          tema: "Eletronistagmógrafos"
          descrição: "Eletronistagmógrafo de dois canais"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico vestibular"
          local.hospitalar: "Otoneurologia"
          local.hospitalar: "Neurologia"

    - Indivíduo:
        nome: EQU.186
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.CIR"
          código: "EQU.186"
          tema: "Resfriadores"
          descrição: "Resfriador elétrico"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio laboratorial"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.187
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.187"
          tema: "Termômetros"
          descrição: "Termômetro"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico clínico"
          local.hospitalar: "Enfermagem"
          local.hospitalar: "Consultórios"

    - Indivíduo:
        nome: EQU.188
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.ANA"
          código: "EQU.188"
          tema: "Cronômetros"
          descrição: "Cronômetro"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Avaliação funcional"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Pesquisa"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.189
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.189"
          tema: "Diapasões"
          descrição: "Diapasão"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico auditivo"
          local.hospitalar: "Otorrinolaringologia"
          local.hospitalar: "Clínica geral"

    - Indivíduo:
        nome: EQU.190
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.190"
          tema: "Eletroencefalógrafos"
          descrição: "Eletroencefalógrafo digital"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico neurológico"
          local.hospitalar: "UTI"
          local.hospitalar: "Neurologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.191
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.191"
          tema: "Fotoestimuladores"
          descrição: "Fotoestimulador digital"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico neurológico"
          local.hospitalar: "Neurologia"
          local.hospitalar: "Pesquisa"

    - Indivíduo:
        nome: EQU.192
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.192"
          tema: "Bicos"
          descrição: "Bico de bunsen com válvula reguladora"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio laboratorial"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.193
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.193"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.194
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.194"
          tema: "Máquinass"
          descrição: "Máquinas cicladoras para diálise peritonial"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia renal"
          local.hospitalar: "UTI"
          local.hospitalar: "Nefrologia"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.195
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.195"
          tema: "Banhos"
          descrição: "Banho Maria tipo metabólico"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Pesquisa"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.196
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.196"
          tema: "Rotores"
          descrição: "Rotor de punho"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Reabilitação física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Terapia ocupacional"

    - Indivíduo:
        nome: EQU.197
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.197"
          tema: "Capelas"
          descrição: "Capela de fluxo laminar"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Biossegurança"
          local.hospitalar: "Laboratório clínico"
          local.hospitalar: "Pesquisa"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.198
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.198"
          tema: "Medidores"
          descrição: "Medidor geiger"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Monitoramento radiológico"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Pesquisa"

    - Indivíduo:
        nome: EQU.199
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.199"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.200
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.ANA"
          código: "EQU.200"
          tema: "Termos"
          descrição: "Termo higrômetro"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Monitoramento ambiental"
          local.hospitalar: "Laboratório clínico"
          local.hospitalar: "Farmácia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.201
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.201"
          tema: "Sistemas"
          descrição: "Sistema digital de armazenamento de imagens"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico por imagem"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Arquivo médico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.202
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.202"
          tema: "Colunas"
          descrição: "Coluna cromatográfica"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Química"
          local.hospitalar: "Laboratório clínico"
          local.hospitalar: "Pesquisa"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.203
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.203"
          tema: "Sistemas"
          descrição: "Sistema de eletroforese"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Biologia"
          local.hospitalar: "Laboratório clínico"
          local.hospitalar: "Pesquisa"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.204
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.204"
          tema: "Evaporadores"
          descrição: "Evaporador de tubos rotativo"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Química"
          local.hospitalar: "Laboratório clínico"
          local.hospitalar: "Pesquisa"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.205
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.205"
          tema: "Freezeres"
          descrição: "Freezer doméstico"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Armazenamento clínico"
          local.hospitalar: "Farmácia"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.206
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.206"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.207
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.CIR"
          equipamento.médico: "Equipamento cirúrgico"
          código: "EQU.207"
          tema: "Arcos"
          descrição: "Arco cirúrgico"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico por imagem"
          local.hospitalar: "Centro cirúrgico"
          local.hospitalar: "Radiologia"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.208
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.208"
          tema: "Aquecedores"
          descrição: "Aquecedor de sangue"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio transfusional"
          local.hospitalar: "UTI"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.209
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.209"
          tema: "Estimuladores"
          descrição: "Estimulador de nervo periférico"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico neuromuscular"
          local.hospitalar: "Neurologia"
          local.hospitalar: "Fisioterapia"

    - Indivíduo:
        nome: EQU.210
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.dispositivo.pessoal: "DIS.PES"
          é.pertencente.a: "Med.Dispositivo"
          código: "EQU.210"
          tema: "Jogos"
          descrição: "Jogo de polias"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Reabilitação física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Terapia ocupacional"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.211
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.211"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.212
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.212"
          tema: "Escadas"
          descrição: "Escada para ombro e dedo"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Reabilitação física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Terapia ocupacional"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.213
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.dispositivo.pessoal: "DIS.PES"
          é.pertencente.a: "Med.Dispositivo"
          código: "EQU.213"
          tema: "Bicicletas"
          descrição: "Bicicleta ergométrica"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Avaliação"
          função.hospitalar: "Reabilitação"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Cardiologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.214
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.214"
          tema: "Rodas"
          descrição: "Roda de ombro"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Reabilitação física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Terapia ocupacional"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.215
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.dispositivo.pessoal: "DIS.PES"
          é.pertencente.a: "Med.Dispositivo"
          código: "EQU.215"
          tema: "Jogos"
          descrição: "Jogo de halteres"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Reabilitação física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Academia hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.216
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.216"
          tema: "Rolos"
          descrição: "Rolo de punho"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Reabilitação física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Terapia ocupacional"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.217
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.217"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.218
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.218"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.219
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.GAS"
          código: "EQU.219"
          tema: "Centrais"
          descrição: "Central de vácuo clínico"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Infraestrutura Hospitalar"
          local.hospitalar: "UTI"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.220
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.dispositivo.pessoal: "DIS.PES"
          é.pertencente.a: "Med.Dispositivo"
          código: "EQU.220"
          tema: "Jogos"
          descrição: "Jogo de muletas canadenses"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio à mobilidade"
          local.hospitalar: "Ortopedia"
          local.hospitalar: "Reabilitação"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.221
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.221"
          tema: "Motogeradores"
          descrição: "Motogerador"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Infraestrutura técnica"
          local.hospitalar: "Hospital"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.222
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.222"
          tema: "Câmaras"
          descrição: "Câmara hiperbárica"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia especializada"
          local.hospitalar: "UTI"
          local.hospitalar: "Medicina hiperbárica"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.223
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.223"
          tema: "Aparelhos"
          descrição: "Aparelho de DVD"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio educacional"
          local.hospitalar: "Ensino e treinamento"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.224
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.LAB"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.224"
          tema: "Analisadores"
          descrição: "Analisador automático para Na+ - K+ e Cl"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Bioquímica"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.225
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.225"
          tema: "Agitadores"
          descrição: "Agitador Kline"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Sorologia"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.226
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.226"
          tema: "Agitadores"
          descrição: "Agitador de plaquetas"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Hematologia"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.227
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.227"
          tema: "Agitadores"
          descrição: "Agitador de tubos"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Hematologia"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.228
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.LAB"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.228"
          tema: "Analisadores"
          descrição: "Analisador automático para bioquímica"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Bioquímica"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.229
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.229"
          tema: "Analisadores"
          descrição: "Analisador para Ca++ e pH"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Bioquímica"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.230
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.230"
          tema: "Fotômetros"
          descrição: "Fotômetro de chama"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Química"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.231
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.231"
          tema: "Fotômetros"
          descrição: "Fotômetro para leitura em microplacas"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Imunologia"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.232
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.EXA"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de exame"
          código: "EQU.232"
          tema: "Mesas"
          descrição: "Mesa para exames em madeira"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio clínico"
          local.hospitalar: "Consultórios"
          local.hospitalar: "Enfermagem"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.233
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.233"
          tema: "Espectrofotômetros"
          descrição: "Espectrofotômetro de absorção atômica"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Química"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.234
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.LAB"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.234"
          tema: "Analisadores"
          descrição: "Analisador de pH"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Bioquímica"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.235
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.235"
          tema: "Secadoras"
          descrição: "Secador de lâminas"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Histologia"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.236
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.236"
          tema: "Tituladores"
          descrição: "Titulador"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Química"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.237
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.237"
          tema: "Pipetadores"
          descrição: "Pipetador automático"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Apoiotécnico"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.238
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.RAD"
          código: "EQU.238"
          tema: "Aparelhos"
          descrição: "Aparelho de raio X fixo"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico por imagem"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.239
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.RAD"
          código: "EQU.239"
          tema: "Aparelhos"
          descrição: "Aparelho de raio X móvel"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico por imagem"
          local.hospitalar: "UTI"
          local.hospitalar: "Emergência"
          local.hospitalar: "Radiologia"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.240
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.240"
          tema: "Processadoras"
          descrição: "Processadora de filmes"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico por imagem"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Arquivo médico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.241
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.RAD"
          código: "EQU.241"
          tema: "Mamógrafos"
          descrição: "Mamógrafo"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico por imagem"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Mastologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.242
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.242"
          tema: "Ultrassons"
          descrição: "Ultrassom diagnóstico"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico por imagem"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Ginecologia"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.243
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.ANA"
          código: "EQU.243"
          tema: "Modelos"
          descrição: "Modelo anatômico"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Ensino"
          função.hospitalar: "Treinamento"
          local.hospitalar: "Educação médica"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.244
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.244"
          tema: "Suportes"
          descrição: "Suporte para tv e vídeo"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio educacional"
          local.hospitalar: "Ensino e treinamento"
          local.hospitalar: "Salas de espera"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.245
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.RAD"
          código: "EQU.245"
          tema: "Tomógrafos"
          descrição: "Tomógrafo computadorizado multislice"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico por imagem"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Centro diagnóstico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.246
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.246"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.247
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.247"
          tema: "Bombas"
          descrição: "Bomba injetora de contraste"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Apoio diagnóstico por imagem"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Tomografia"

    - Indivíduo:
        nome: EQU.248
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.248"
          tema: "Bilirrubinômetros"
          descrição: "Bilirrubinômetro"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico Neonatal"
          local.hospitalar: "Pediatria"
          local.hospitalar: "Neonatologia"

    - Indivíduo:
        nome: EQU.249
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.FRE"
          código: "EQU.249"
          tema: "Refrigeradores"
          descrição: "Refrigerador laboratorial"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Armazenamento laboratorial"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.250
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.250"
          tema: "Relógios"
          descrição: "Relógio de ponto"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio administrativo"
          local.hospitalar: "Administração hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.251
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.251"
          tema: "Aparelhos"
          descrição: "Aparelho de fax"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio administrativo"
          local.hospitalar: "Escritório"
          local.hospitalar: "Recepção"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.252
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.252"
          tema: "Arquivos"
          descrição: "Arquivo deslizante mecânico"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio administrativo"
          local.hospitalar: "Arquivo médico"
          local.hospitalar: "Escritório"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.253
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de transporte medicinal"
          código: "EQU.253"
          tema: "Carros"
          descrição: "Carro de prontuários"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio administrativo"
          local.hospitalar: "Enfermagem"
          local.hospitalar: "Recepção"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.254
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.254"
          tema: "Cofres"
          descrição: "Cofre de segurança"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Armazenamento seguro"
          local.hospitalar: "Farmácia"
          local.hospitalar: "Administração"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.255
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.255"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.256
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.256"
          tema: "Relógios"
          descrição: "Relógio protocolador de documentos"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio administrativo"
          local.hospitalar: "Escritório"
          local.hospitalar: "Recepção"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.257
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.257"
          tema: "Centrífugas"
          descrição: "Centrífuga refrigerada"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Hematologia"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.258
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.258"
          tema: "Pias"
          descrição: "Pia de escovação"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Higiene cirúrgica"
          local.hospitalar: "Centro cirúrgico"
          local.hospitalar: "Enfermagem"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.259
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.259"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.260
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.260"
          tema: "Ecocardiógrafos"
          descrição: "Ecocardiógrafo"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico cardiológico"
          local.hospitalar: "UTI"
          local.hospitalar: "Cardiologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.261
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.261"
          tema: "Escadas"
          descrição: "Escada de canto"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Reabilitação física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Terapia ocupacional"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.262
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.262"
          tema: "Espelhos"
          descrição: "Espelho de postura"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Avaliação postural"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Ortopedia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.263
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.263"
          tema: "Fitas"
          descrição: "Fita métrica"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Avaliação antropométrica"
          local.hospitalar: "Nutrição"
          local.hospitalar: "Enfermagem"

    - Indivíduo:
        nome: EQU.264
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.264"
          tema: "Tatamees"
          descrição: "Tatame"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Reabilitação"
          função.hospitalar: "Exercício"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Pediatria"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.265
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.265"
          tema: "Coagulômetros"
          descrição: "Coagulômetro"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico laboratorial"
          local.hospitalar: "Hematologia"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.266
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.266"
          tema: "Deionizadores"
          descrição: "Deionizador"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Apoio laboratorial"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.267
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.267"
          tema: "Diluidores"
          descrição: "Diluidor para contador de células"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Apoio laboratorial"
          local.hospitalar: "Hematologia"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.268
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.268"
          tema: "Afiadores"
          descrição: "Afiador de facas"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Cozinha hospitalar"
          local.hospitalar: "Esterilização"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.269
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.CLA"
          código: "EQU.269"
          tema: "Autoclaves"
          descrição: "Autoclave rápida"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Esterilização"
          local.hospitalar: "Centro cirúrgico"
          local.hospitalar: "Odontologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.270
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.270"
          tema: "Banhos"
          descrição: "Banho Maria para descongelar plasma"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio transfusional"
          local.hospitalar: "Hemoterapia"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.271
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.MAC"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de transporte de pacientes"
          código: "EQU.271"
          tema: "Macas"
          descrição: "Maca de transferência"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Transporte Hospitalar"
          local.hospitalar: "Centro cirúrgico"
          local.hospitalar: "Internação"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.272
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CIR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário cirúrgico"
          código: "EQU.272"
          tema: "Mesas"
          descrição: "Mesa auxiliar com cuba"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cirúrgico"
          local.hospitalar: "Centro cirúrgico"
          local.hospitalar: "Enfermagem"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.273
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.EXA"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de exame"
          código: "EQU.273"
          tema: "Cadeiras"
          descrição: "Cadeira para turbilhão"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Reabilitação física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Hidroterapia"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.274
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.274"
          tema: "Pares"
          descrição: "Par pronosupinador"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Reabilitação física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Terapia ocupacional"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.275
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.275"
          tema: "Podoscópios"
          descrição: "Podoscópio"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Avaliação podológica"
          local.hospitalar: "Ortopedia"
          local.hospitalar: "Fisioterapia"

    - Indivíduo:
        nome: EQU.276
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.276"
          tema: "Recursos"
          descrição: "Recursos para crioterapia"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Ortopedia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.277
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.277"
          tema: "Tábuas"
          descrição: "Tábua de quadríceps"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Reabilitação física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Terapia ocupacional"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.278
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.278"
          tema: "Tanques"
          descrição: "Tanque de hubbard"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Hidroterapia"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Reabilitação"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.279
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.279"
          tema: "Tenss"
          descrição: "Tens e Fes"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Eletroterapia"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Terapia ocupacional"

    - Indivíduo:
        nome: EQU.280
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.280"
          tema: "Timeres"
          descrição: "Timer"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          função.hospitalar: "Clínico"
          local.hospitalar: "Laboratório clínico"
          local.hospitalar: "Fisioterapia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.281
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.281"
          tema: "Turbilhões"
          descrição: "Turbilhão para membros inferiores"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Hidroterapia"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Reabilitação"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.282
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.282"
          tema: "Turbilhões"
          descrição: "Turbilhão para membros superiores"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Hidroterapia"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Reabilitação"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.283
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.283"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.284
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CIR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário cirúrgico"
          código: "EQU.284"
          tema: "Mesas"
          descrição: "Mesa cirúrgica obstétrica"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Cirúrgico"
          função.hospitalar: "Ginecológico"
          local.hospitalar: "Centro cirúrgico"
          local.hospitalar: "Obstetrícia"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.285
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.285"
          tema: "Cardiotocógrafos"
          descrição: "Cardiotocógrafo"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Monitoramento fetal"
          local.hospitalar: "Obstetrícia"
          local.hospitalar: "Maternidade"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.286
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.286"
          tema: "Aparelhos"
          descrição: "Aparelho de tração lombar e cervical"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia ortopédica"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Ortopedia"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.287
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.287"
          tema: "Barras"
          descrição: "Barra de ling"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Reabilitação física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Terapia ocupacional"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.288
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.dispositivo.pessoal: "DIS.PES"
          é.pertencente.a: "Med.Dispositivo"
          código: "EQU.288"
          tema: "Barras"
          descrição: "Barra de apóio"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio à mobilidade"
          local.hospitalar: "Banheiros"
          local.hospitalar: "Reabilitação"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.289
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.dispositivo.pessoal: "DIS.PES"
          é.pertencente.a: "Med.Dispositivo"
          código: "EQU.289"
          tema: "Andadeiras"
          descrição: "Andadeira"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio à mobilidade"
          local.hospitalar: "Geriatria"
          local.hospitalar: "Reabilitação"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.290
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.290"
          tema: "Exercitadores"
          descrição: "Exercitador de mãos"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Reabilitação física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Terapia ocupacional"

    - Indivíduo:
        nome: EQU.291
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.291"
          tema: "Eletroestimuladores"
          descrição: "Eletroestimulador com corrente galvânica farádica"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Eletroterapia"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Terapia ocupacional"

    - Indivíduo:
        nome: EQU.292
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.292"
          tema: "Exercitadores"
          descrição: "Exercitador de membros inferiores"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Reabilitação física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Terapia ocupacional"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.293
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.RAD"
          código: "EQU.293"
          tema: "Ressonâncias"
          descrição: "Ressonância nuclear magnética"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico por imagem"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Centro diagnóstico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.294
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.294"
          tema: "Aspiradores"
          descrição: "Aspirador de pó"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          função.hospitalar: "Limpeza"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.295
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.295"
          tema: "Balanças"
          descrição: "Balança tipo plataforma"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Avaliação física"
          função.hospitalar: "Logística"
          local.hospitalar: "Enfermagem"
          local.hospitalar: "Almoxarifado"

    - Indivíduo:
        nome: EQU.296
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.296"
          tema: "Bigornas"
          descrição: "Bigorna"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.297
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.297"
          tema: "Bombas"
          descrição: "Bomba de vácuo com rotor de paletas"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          função.hospitalar: "Laboratorial"
          local.hospitalar: "Laboratório clínico"
          local.hospitalar: "Esterilização"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.298
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.298"
          tema: "Cabines"
          descrição: "Cabine para pintura"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.299
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.299"
          tema: "Calandras"
          descrição: "Calandra horizontal"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio lavanderia"
          local.hospitalar: "Lavanderia hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.300
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.300"
          tema: "Carregadores"
          descrição: "Carregador de bateria"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Engenharia clínica"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.301
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de transporte"
          código: "EQU.301"
          tema: "Carros"
          descrição: "Carro pallets"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio logístico"
          local.hospitalar: "Almoxarifado"
          local.hospitalar: "Lavanderia"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.302
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          é.contaminado: "Roupa.Limpa"
          mobiliário.médico: "Móbiliário de transporte de hoteleria"
          código: "EQU.302"
          tema: "Carros"
          descrição: "Carro para transporte de roupa limpa"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio logístico"
          local.hospitalar: "Lavanderia hospitalar"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.303
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de transporte de hoteleria"
          código: "EQU.303"
          tema: "Carros"
          descrição: "Carro para transporte de roupa molhada"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio logístico"
          local.hospitalar: "Lavanderia hospitalar"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.304
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de transporte de hoteleria"
          código: "EQU.304"
          tema: "Carros"
          descrição: "Carro para transporte de roupa seca"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio logístico"
          local.hospitalar: "Lavanderia hospitalar"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.305
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          é.contaminado: "Roupa.Suja"
          mobiliário.médico: "Móbiliário de transporte de hoteleria"
          código: "EQU.305"
          tema: "Carros"
          descrição: "Carro para transporte de roupa suja"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio logístico"
          local.hospitalar: "Lavanderia hospitalar"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.306
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.306"
          tema: "Centrífugas"
          descrição: "Centrífuga de roupas"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio lavanderia"
          local.hospitalar: "Lavanderia hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.307
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.GAS"
          código: "EQU.307"
          tema: "Compressores"
          descrição: "Compressor de ar"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Engenharia clínica"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.308
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.308"
          tema: "Conjuntos"
          descrição: "Conjunto de ferramentas para eletrônica"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.309
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.309"
          tema: "Conjuntos"
          descrição: "Conjunto de ferramentas para mecânica"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.310
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.310"
          tema: "Conjuntos"
          descrição: "Conjunto de ferramentas para refrigeração"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.311
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.311"
          tema: "Engraxadeiras"
          descrição: "Engraxadeira"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.312
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.energético: "EQU.ENE"
          código: "EQU.312"
          tema: "Equipamentos"
          descrição: "Equipamento de solda elétrico"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.313
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.313"
          tema: "Esmerilhadeiras"
          descrição: "Esmerilhadeira de bancada"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.314
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.314"
          tema: "Esmerilhadeiras"
          descrição: "Esmerilhadeira"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.315
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.energético: "EQU.ENE"
          código: "EQU.315"
          tema: "Ferros"
          descrição: "Ferro elétrico industrial"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio lavanderia"
          local.hospitalar: "Lavanderia hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.316
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.316"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.317
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          é.equipamento.energético: "EQU.ENE"
          código: "EQU.317"
          tema: "Fontes"
          descrição: "Fonte de alimentação elétrica"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Engenharia clínica"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.318
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.ANA"
          código: "EQU.318"
          tema: "Frequencímetros"
          descrição: "Frequencímetro"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Engenharia clínica"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.319
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.319"
          tema: "Fresadoras"
          descrição: "Fresadora universal"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.320
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.320"
          tema: "Furadeiras"
          descrição: "Furadeira de bancada"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.321
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.321"
          tema: "Furadeiras"
          descrição: "Furadeira de coluna"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.322
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.energético: "EQU.ENE"
          código: "EQU.322"
          tema: "Furadeiras"
          descrição: "Furadeira elétrica de impacto"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.323
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.323"
          tema: "Geradores"
          descrição: "Gerador de sinais"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Engenharia clínica"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.324
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.324"
          tema: "Grampeadores"
          descrição: "Grampeador"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio administrativo"
          local.hospitalar: "Escritório"
          local.hospitalar: "Enfermagem"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.325
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.325"
          tema: "Grampeadores"
          descrição: "Grampeador pneumático"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.326
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.326"
          tema: "Guilhotinas"
          descrição: "Guilhotina"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio administrativo"
          local.hospitalar: "Escritório"
          local.hospitalar: "Almoxarifado"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.327
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.327"
          tema: "Lixadeiras"
          descrição: "Lixadeira de disco"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.328
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.328"
          tema: "Macacos"
          descrição: "Macaco hidráulico"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.329
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.329"
          tema: "Máquinas"
          descrição: "Máquina de costura industrial"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio lavanderia"
          local.hospitalar: "Lavanderia hospitalar"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.330
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.330"
          tema: "Máquinas"
          descrição: "Máquina de overloque"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio lavanderia"
          local.hospitalar: "Lavanderia hospitalar"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.331
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de transporte"
          código: "EQU.331"
          tema: "Carros"
          descrição: "Carro plataforma"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio logístico"
          local.hospitalar: "Almoxarifado"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.332
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.332"
          tema: "Flangeadeiras"
          descrição: "Flangeadeira"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.333
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.ANA"
          código: "EQU.333"
          tema: "Megômetros"
          descrição: "Megômetro"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Engenharia clínica"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.334
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.334"
          tema: "Micrótomos"
          descrição: "Micrótomo de congelação"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Histologia"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.335
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.335"
          tema: "Moresas"
          descrição: "Morsa para bancada"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.336
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.energético: "EQU.ENE"
          código: "EQU.336"
          tema: "Amperímetros"
          descrição: "Amperímetro"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Engenharia clínica"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.337
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.ANA"
          código: "EQU.337"
          tema: "Multímetros"
          descrição: "Multímetro"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Engenharia clínica"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.338
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.ANA"
          código: "EQU.338"
          tema: "Multímetros"
          descrição: "Multímetro digital"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Engenharia clínica"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.339
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.339"
          tema: "Paineis"
          descrição: "Painel de ferramentas"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.340
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.340"
          tema: "Pistolas"
          descrição: "Pistola para pintura"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.341
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.energético: "EQU.ENE"
          código: "EQU.341"
          tema: "Plainas"
          descrição: "Plaina elétrica"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.342
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.342"
          tema: "Plainas"
          descrição: "Plaina limadora"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.343
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.343"
          tema: "Policortes"
          descrição: "Policorte"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.344
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.344"
          tema: "Prensas"
          descrição: "Prensa hidráulica"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.345
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.345"
          tema: "Seladoras"
          descrição: "Seladora de embalagens"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Esterilização"
          função.hospitalar: "Logística"
          local.hospitalar: "Esterilização e Central de Material"
          local.hospitalar: "Farmácia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.346
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.346"
          tema: "Serras"
          descrição: "Serra circular de mesa"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.347
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.347"
          tema: "Serras"
          descrição: "Serra de fita"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.348
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.energético: "EQU.ENE"
          código: "EQU.348"
          tema: "Serras"
          descrição: "Serra elétrica"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.349
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.349"
          tema: "Serras"
          descrição: "Serra tico tico"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.350
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.ANA"
          código: "EQU.350"
          tema: "Tacômetros"
          descrição: "Tacômetro"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Engenharia clínica"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.351
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.351"
          tema: "Tornos"
          descrição: "Torno de bancada"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.352
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.352"
          tema: "Tornos"
          descrição: "Torno para tubos"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.353
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.353"
          tema: "Tupias"
          descrição: "Tupia moldureira"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.354
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.354"
          tema: "Lavadoras"
          descrição: "Lavadora de roupas"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio lavanderia"
          local.hospitalar: "Lavanderia hospitalar"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.355
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.355"
          tema: "Prensas"
          descrição: "Prensa para roupas"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio lavanderia"
          local.hospitalar: "Lavanderia hospitalar"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.356
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.356"
          tema: "Osciloscópios"
          descrição: "Osciloscópio"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Engenharia clínica"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.357
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.357"
          tema: "Politrizes"
          descrição: "Politriz lixadeira"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.358
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.358"
          tema: "Conjuntos"
          descrição: "Conjunto de solda oxiacetileno"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.359
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.359"
          tema: "Lixadeiras"
          descrição: "Lixadeira de fita"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.360
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.360"
          tema: "Garrotes"
          descrição: "Garrote pneumático"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Apoio clínico"
          local.hospitalar: "Coleta"
          local.hospitalar: "Enfermagem"

    - Indivíduo:
        nome: EQU.361
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.361"
          tema: "Amaciadores"
          descrição: "Amaciador de carne"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          local.hospitalar: "Cozinha hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.362
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.362"
          tema: "Aparelhos"
          descrição: "Aparelho de Karl Fischer"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Química"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.363
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.363"
          tema: "Balanças"
          descrição: "Balança eletrônica"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Nutrição"
          local.hospitalar: "Laboratório clínico"
          local.hospitalar: "Nutrição"

    - Indivíduo:
        nome: EQU.364
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.energético: "EQU.ENE"
          código: "EQU.364"
          tema: "Batedeiras"
          descrição: "Batedeira elétrica"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          local.hospitalar: "Cozinha hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.365
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.365"
          tema: "Batedeiras"
          descrição: "Batedeira industrial"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          local.hospitalar: "Cozinha hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.366
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.366"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.367
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.energético: "EQU.ENE"
          código: "EQU.367"
          tema: "Cafeteiras"
          descrição: "Cafeteira elétrica"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          local.hospitalar: "Cozinha hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.368
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.368"
          tema: "Cafeteiras"
          descrição: "Cafeteira industrial"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          local.hospitalar: "Cozinha hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.369
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          é.contaminado: "Equip.Sujo"
          mobiliário.médico: "Móbiliário de transporte"
          código: "EQU.369"
          tema: "Carros"
          descrição: "Carro para transporte de material contaminado"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio logístico"
          local.hospitalar: "Esterilização e Central de Material"
          local.hospitalar: "Enfermagem"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.370
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de transporte"
          código: "EQU.370"
          tema: "Carros"
          descrição: "Carro fechado para transporte de material"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio logístico"
          local.hospitalar: "Esterilização e Central de Material"
          local.hospitalar: "Enfermagem"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.371
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.371"
          tema: "Centrífugas"
          descrição: "Centrífuga para alimentos"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          local.hospitalar: "Cozinha hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.372
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.372"
          tema: "Chapas"
          descrição: "Chapa para grelhados"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          local.hospitalar: "Cozinha hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.373
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.373"
          tema: "Descascadores"
          descrição: "Descascador de alimentos"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          local.hospitalar: "Cozinha hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.374
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.374"
          tema: "Desumidificadores"
          descrição: "Desumidificador de ambiente"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Controle ambiental"
          local.hospitalar: "Farmácia"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.375
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.375"
          tema: "Estornadores"
          descrição: "Estornador de tambor"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Lavanderia hospitalar"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.376
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.376"
          tema: "Espectrofotômetros"
          descrição: "Espectrofotômetro ultravioleta"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Bioquímica"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.377
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.377"
          tema: "Extratores"
          descrição: "Extrator de suco"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          local.hospitalar: "Cozinha hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.378
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.378"
          tema: "Filtros"
          descrição: "Filtro de água"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio ambiental"
          local.hospitalar: "Cozinha hospitalar"
          local.hospitalar: "Enfermagem"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.379
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.379"
          tema: "Fogões"
          descrição: "Fogão industrial"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          local.hospitalar: "Cozinha hospitalar"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.380
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.380"
          tema: "Fogões"
          descrição: "Fogão"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          local.hospitalar: "Cozinha hospitalar"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.381
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          é.equipamento.energético: "EQU.ENE"
          código: "EQU.381"
          tema: "Fornos"
          descrição: "Forno elétrico"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          local.hospitalar: "Cozinha hospitalar"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.382
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          é.equipamento.energético: "EQU.ENE"
          código: "EQU.382"
          tema: "Fornos"
          descrição: "Forno industrial"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          local.hospitalar: "Cozinha hospitalar"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.383
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          é.equipamento.energético: "EQU.ENE"
          código: "EQU.383"
          tema: "Fornos"
          descrição: "Forno de micro-ondas"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          local.hospitalar: "Cozinha hospitalar"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.384
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.energético: "EQU.ENE"
          código: "EQU.384"
          tema: "Fritadeiras"
          descrição: "Fritadeira elétrica"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          local.hospitalar: "Cozinha hospitalar"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.385
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.385"
          tema: "Geladeiras"
          descrição: "Geladeira industrial"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Armazenamento térmico"
          local.hospitalar: "Cozinha hospitalar"
          local.hospitalar: "Nutrição"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.386
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.386"
          tema: "Lavadoras"
          descrição: "Lavadora de louça"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          local.hospitalar: "Cozinha hospitalar"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.387
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.LAB"
          código: "EQU.387"
          tema: "Lavadoras"
          descrição: "Lavadora por ultrassom"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Esterilização"
          função.hospitalar: "Laboratorial"
          local.hospitalar: "Esterilização e Central de Material"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.388
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.388"
          tema: "Liquidificadores"
          descrição: "Liquidificador industrial"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          local.hospitalar: "Cozinha hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.389
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.389"
          tema: "Liquidificadores"
          descrição: "Liquidificador"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          local.hospitalar: "Cozinha hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.390
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.390"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.391
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.391"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.392
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.392"
          tema: "Processadores"
          descrição: "Processador de alimentos"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          local.hospitalar: "Cozinha hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.393
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.393"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.394
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.394"
          tema: "Torneiras"
          descrição: "Torneira acionada sem as mãos"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Higiene"
          função.hospitalar: "Controle de infecção"
          local.hospitalar: "Esterilização e Central de Material"
          local.hospitalar: "Banheiros"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.395
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.395"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.396
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.396"
          tema: "Trituradores"
          descrição: "Triturador de detritos"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio ambiental"
          função.hospitalar: "Limpeza"
          local.hospitalar: "Esterilização e Central de Material"
          local.hospitalar: "Cozinha"
          local.hospitalar: "Manutenção"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.397
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.397"
          tema: "Aparelhos"
          descrição: "Aparelho de corrente interferencial"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Eletroterapia"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Terapia ocupacional"

    - Indivíduo:
        nome: EQU.398
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.GAS"
          código: "EQU.398"
          tema: "Ventiladores"
          descrição: "Ventilador volumétrico móvel"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia respiratória"
          local.hospitalar: "UTI"
          local.hospitalar: "Emergência"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.399
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.399"
          tema: "Polarímetros"
          descrição: "Polarímetro"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Química"
          local.hospitalar: "Laboratório clínico"
          local.hospitalar: "Pesquisa"

    - Indivíduo:
        nome: EQU.400
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.400"
          tema: "Aparelhos"
          descrição: "Aparelho de jateamento"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Odontológico"
          função.hospitalar: "Limpeza"
          local.hospitalar: "Odontologia"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.401
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.401"
          tema: "Banhos"
          descrição: "Banho de parafina em aço inoxidável"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Reabilitação"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.402
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.402"
          tema: "Câmaras"
          descrição: "Câmara mortuária"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio funerário"
          local.hospitalar: "Necrotério"
          local.hospitalar: "Hospital"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.403
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.NEC"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de necrotério"
          código: "EQU.403"
          tema: "Carros"
          descrição: "Carro para transporte de cadáveres"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio funerário"
          local.hospitalar: "Necrotério"
          local.hospitalar: "Hospital"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.404
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.404"
          tema: "Fluorímetros"
          descrição: "Fluorímetro"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Química"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.405
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.HOT"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de apóio ou de hoteleria"
          código: "EQU.405"
          tema: "Mesas"
          descrição: "Mesa de passar roupa"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio lavanderia"
          local.hospitalar: "Lavanderia hospitalar"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.406
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.NEC"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de necrotério"
          código: "EQU.406"
          tema: "Mesas"
          descrição: "Mesa para autópsia"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio necroscópico"
          local.hospitalar: "Necrotério"
          local.hospitalar: "Medicina legal"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.407
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.407"
          tema: "Secadoras"
          descrição: "Secadora de roupas"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio lavanderia"
          local.hospitalar: "Lavanderia hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.408
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.408"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.409
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          é.contaminado: "Equip.Sujo"
          mobiliário.médico: "Móbiliário de transporte"
          código: "EQU.409"
          tema: "Carros"
          descrição: "Carro para transporte de detritos"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio ambiental"
          local.hospitalar: "Limpeza hospitalar"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.410
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.410"
          tema: "Estufas"
          descrição: "Estufa para secagem e esterilização"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Esterilização"
          função.hospitalar: "Laboratorial"
          local.hospitalar: "Esterilização e Central de Material"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.411
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.411"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.412
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.RAD"
          código: "EQU.412"
          tema: "Câmaras"
          descrição: "Câmara multiformato à laser ou câmara à laser"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico por imagem"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Arquivo médico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.413
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.NEC"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de necrotério"
          código: "EQU.413"
          tema: "Carros"
          descrição: "Carro para transporte de urna funerária"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio funerário"
          local.hospitalar: "Necrotério"
          local.hospitalar: "Hospital"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.414
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.414"
          tema: "Dobradeiras"
          descrição: "Dobradeira de tubos coluna fixa"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Oficina de manutenção hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.415
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.415"
          tema: "Impressoras"
          descrição: "Impressora a seco"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico por imagem"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Arquivo médico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.416
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.416"
          tema: "Aparelhos"
          descrição: "Aparelho de litotripsia extracorpórea"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia urológica"
          local.hospitalar: "Urologia"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.417
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de transporte de hoteleria"
          código: "EQU.417"
          tema: "Carros"
          descrição: "Carro para transporte de alimento"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio nutricional"
          local.hospitalar: "Nutrição"
          local.hospitalar: "Refeitório"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.418
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.CLA"
          código: "EQU.418"
          tema: "Autoclaves"
          descrição: "Autoclave para central de esterilização"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Esterilização"
          local.hospitalar: "Esterilização e Central de Material"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.419
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de transporte medicinal"
          código: "EQU.419"
          tema: "Carros"
          descrição: "Carro para transporte de medicamentos"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio farmacêutico"
          local.hospitalar: "Farmácia"
          local.hospitalar: "Enfermagem"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.420
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.HOT"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de apóio ou de hoteleria"
          código: "EQU.420"
          tema: "Mesas"
          descrição: "Mesa para dobradura de roupas"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio lavanderia"
          local.hospitalar: "Lavanderia hospitalar"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.421
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.LAB"
          código: "EQU.421"
          tema: "Lavadoras"
          descrição: "Lavadora de vidraria para laboratório"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio laboratorial"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.422
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          é.contaminado: "Equip.Limpo"
          mobiliário.médico: "Móbiliário de transporte de hoteleria"
          código: "EQU.422"
          tema: "Carros"
          descrição: "Carro para transporte de material limpo"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio logístico"
          local.hospitalar: "Esterilização e Central de Material"
          local.hospitalar: "Enfermagem"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.423
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.423"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.424
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.424"
          tema: "Protetores"
          descrição: "Protetor de tireóide"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Proteção radiológica"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Odontologia"

    - Indivíduo:
        nome: EQU.425
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.425"
          tema: "Sistemas"
          descrição: "Sistema de videoendoscopia digestiva"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico endoscópico"
          local.hospitalar: "Gastroenterologia"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.426
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.426"
          tema: "Microscópios"
          descrição: "Microscópio trinocular"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico laboratorial"
          local.hospitalar: "Laboratório clínico"
          local.hospitalar: "Pesquisa"

    - Indivíduo:
        nome: EQU.427
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.427"
          tema: "Refratores"
          descrição: "Refrator computadorizado"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico oftalmológico"
          local.hospitalar: "Oftalmologia"

    - Indivíduo:
        nome: EQU.428
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.428"
          tema: "Serras"
          descrição: "Serra para esterno e osso"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Cirúrgico ortopédico"
          local.hospitalar: "Centro cirúrgico"
          local.hospitalar: "Ortopedia"

    - Indivíduo:
        nome: EQU.429
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.429"
          tema: "Topógrafos"
          descrição: "Topógrafo de córnea"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico oftalmológico"
          local.hospitalar: "Oftalmologia"

    - Indivíduo:
        nome: EQU.430
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.430"
          tema: "Faixass"
          descrição: "Faixas elásticas"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Reabilitação física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Terapia ocupacional"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.431
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.431"
          tema: "Ganhos"
          descrição: "Ganho de inserção"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Audiologia"
          função.hospitalar: "Diagnóstico"
          local.hospitalar: "Otorrinolaringologia"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.432
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.432"
          tema: "Microcentrífugas"
          descrição: "Microcentrífuga"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Hematologia"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.433
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.433"
          tema: "Biômetros"
          descrição: "Biômetro"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico oftalmológico"
          local.hospitalar: "Oftalmologia"

    - Indivíduo:
        nome: EQU.434
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.434"
          tema: "Extratores"
          descrição: "Extrator de plasma"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Hemoterapia"
          função.hospitalar: "Laboratorial"
          local.hospitalar: "Banco de sangue"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.435
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.435"
          tema: "Hemoglobinômetros"
          descrição: "Hemoglobinômetro"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico laboratorial"
          local.hospitalar: "Hematologia"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.436
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.436"
          tema: "Máquinas"
          descrição: "Máquina de circulação extracorpórea"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia cardiovascular"
          local.hospitalar: "UTI"
          local.hospitalar: "Cirurgia cardíaca"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.437
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.437"
          tema: "Passas"
          descrição: "Passa chassi"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico por imagem"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Arquivo médico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.438
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.438"
          tema: "Retinógrafos"
          descrição: "Retinógrafo computadorizado"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico oftalmológico"
          local.hospitalar: "Oftalmologia"

    - Indivíduo:
        nome: EQU.439
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.439"
          tema: "Ultrassons"
          descrição: "Ultrassom oftalmológico"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico oftalmológico"
          local.hospitalar: "Oftalmologia"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.440
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.440"
          tema: "Notebookes"
          descrição: "Notebook"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio administrativo"
          local.hospitalar: "Escritório"
          local.hospitalar: "Recepção"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.441
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.441"
          tema: "Moedores"
          descrição: "Moedor de carne"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          local.hospitalar: "Cozinha hospitalar"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.442
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.442"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.443
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.443"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.444
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.444"
          tema: "Aparelhos"
          descrição: "Aparelho de hemodiálise"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia renal"
          local.hospitalar: "UTI"
          local.hospitalar: "Nefrologia"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.445
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.445"
          tema: "Banhos"
          descrição: "Banho Maria histológico"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Histologia"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.446
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.446"
          tema: "Bombas"
          descrição: "Bomba para sucção de leite"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio Neonatal"
          local.hospitalar: "Maternidade"
          local.hospitalar: "Pediatria"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.447
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.EXA"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de exame"
          código: "EQU.447"
          tema: "Cadeiras"
          descrição: "Cadeira para doador de sangue"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Hemoterapia"
          função.hospitalar: "Coleta"
          local.hospitalar: "Banco de sangue"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.448
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.448"
          tema: "Campímetros"
          descrição: "Campímetro computadorizado"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico oftalmológico"
          local.hospitalar: "Oftalmologia"

    - Indivíduo:
        nome: EQU.449
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de exame"
          código: "EQU.449"
          tema: "Carros"
          descrição: "Carro de anestesia simples"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio anestésico"
          local.hospitalar: "Centro cirúrgico"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.450
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.450"
          tema: "Espirômetros"
          descrição: "Espirômetro"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Avaliação respiratória"
          local.hospitalar: "Pneumologia"
          local.hospitalar: "Fisioterapia"

    - Indivíduo:
        nome: EQU.451
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.451"
          tema: "Estereomicroscópios"
          descrição: "Estereomicroscópio"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico laboratorial"
          local.hospitalar: "Laboratório clínico"
          local.hospitalar: "Pesquisa"

    - Indivíduo:
        nome: EQU.452
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.dispositivo.pessoal: "DIS.PES"
          é.pertencente.a: "Med.Dispositivo"
          código: "EQU.452"
          tema: "Jogos"
          descrição: "Jogo de bolas bobath"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Reabilitação física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Terapia ocupacional"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.453
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.LUZ"
          código: "EQU.453"
          tema: "Luzs"
          descrição: "Luz infravermelha"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Dermatologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.454
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.454"
          tema: "Máquinas"
          descrição: "Máquina de gelo"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio cozinha"
          função.hospitalar: "Crioterapia"
          local.hospitalar: "Cozinha hospitalar"
          local.hospitalar: "Fisioterapia"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.455
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.455"
          tema: "Máquinas"
          descrição: "Máquina fotográfica digital"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio educacional"
          função.hospitalar: "Registro"
          local.hospitalar: "Ensino e treinamento"
          local.hospitalar: "Documentação médica"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.456
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.456"
          tema: "Processadoras"
          descrição: "Processadora de tecidos"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Histologia"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.457
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          é.contaminado: "Equip.Limpo"
          código: "EQU.457"
          tema: "Montas"
          descrição: "Monta carga limpo"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio logístico"
          local.hospitalar: "Esterilização e Central de Material"
          local.hospitalar: "Almoxarifado"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.458
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          é.contaminado: "Equip.Sujo"
          código: "EQU.458"
          tema: "Montas"
          descrição: "Monta carga sujo"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio logístico"
          local.hospitalar: "Esterilização e Central de Material"
          local.hospitalar: "Almoxarifado"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.459
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.459"
          tema: "Aceleradores"
          descrição: "Acelerador linear de alta energia"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia oncológica"
          local.hospitalar: "Radioterapia"
          local.hospitalar: "Oncologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.460
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.460"
          tema: "Paquímetros"
          descrição: "Paquímetro oftalmológico"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico oftalmológico"
          local.hospitalar: "Oftalmologia"

    - Indivíduo:
        nome: EQU.461
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.461"
          tema: "Sistemas"
          descrição: "Sistema de osmose reversa"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          função.hospitalar: "Hemodiálise"
          local.hospitalar: "Nefrologia"
          local.hospitalar: "Engenharia clínica"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.462
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.462"
          tema: "BIPAPes"
          descrição: "BIPAP"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia respiratória"
          local.hospitalar: "UTI"
          local.hospitalar: "Pneumologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.463
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.463"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.464
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.NAT"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de internação Neonatal e berçarios"
          código: "EQU.464"
          tema: "Camas"
          descrição: "Cama PPP"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Obstetrícia"
          função.hospitalar: "Parto"
          local.hospitalar: "Maternidade"
          local.hospitalar: "Centro obstétrico"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.465
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          é.equipamento.médico: "EQU.RAD"
          mobiliário.médico: "Móbiliário de exame"
          código: "EQU.465"
          tema: "Carros"
          descrição: "Carro blindado para transporte de rejeitos radioativos"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Proteção radiológica"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Medicina nuclear"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.466
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.466"
          tema: "Caixas"
          descrição: "Caixa de chumbo"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Proteção radiológica"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Medicina nuclear"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.467
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.467"
          tema: "CPAPs"
          descrição: "CPAP"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia respiratória"
          local.hospitalar: "UTI"
          local.hospitalar: "Pneumologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.468
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.468"
          tema: "Criostatos"
          descrição: "Criostato de mesa"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Histologia"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.469
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.dispositivo.pessoal: "DIS.PES"
          é.pertencente.a: "Med.Dispositivo"
          código: "EQU.469"
          tema: "Jogos"
          descrição: "Jogo de rolos de bobath"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Reabilitação física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Terapia ocupacional"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.470
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.470"
          tema: "Leitores"
          descrição: "Leitor ótico"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          função.hospitalar: "Diagnóstico"
          local.hospitalar: "Laboratório clínico"
          local.hospitalar: "Radiologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.471
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.471"
          tema: "Recipientes"
          descrição: "Recipiente para água ultrapura"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio laboratorial"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.472
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.472"
          tema: "Sistemas"
          descrição: "Sistema de aférese"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Hemoterapia"
          função.hospitalar: "Terapia"
          local.hospitalar: "UTI"
          local.hospitalar: "Banco de sangue"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.473
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.473"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.474
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.474"
          tema: "Trações"
          descrição: "Tração cervical mecânica"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia ortopédica"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Ortopedia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.475
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.475"
          tema: "Aparelhos"
          descrição: "Aparelho de som"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio educacional"
          função.hospitalar: "Ambiente"
          local.hospitalar: "Ensino e treinamento"
          local.hospitalar: "Salas de espera"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.476
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.476"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.477
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.477"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.478
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.478"
          tema: "Calibradores"
          descrição: "Calibrador de doses"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Proteção radiológica"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Medicina nuclear"

    - Indivíduo:
        nome: EQU.479
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.479"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.480
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.480"
          tema: "Conjuntos"
          descrição: "Conjunto de proctologia"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico clínico"
          local.hospitalar: "Proctologia"
          local.hospitalar: "Centro cirúrgico"

    - Indivíduo:
        nome: EQU.481
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.481"
          tema: "Estimuladores"
          descrição: "Estimulador tátil"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Terapia sensorial"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Terapia ocupacional"

    - Indivíduo:
        nome: EQU.482
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.482"
          tema: "Pentacameras"
          descrição: "Pentacam"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico oftalmológico"
          local.hospitalar: "Oftalmologia"

    - Indivíduo:
        nome: EQU.483
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.483"
          tema: "Seladoras"
          descrição: "Seladora para bolsa de sangue"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Hemoterapia"
          função.hospitalar: "Logística"
          local.hospitalar: "Banco de sangue"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.484
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.484"
          tema: "Centrais"
          descrição: "Central de ar condicionado"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Infraestrutura ambiental"
          local.hospitalar: "Hospital"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.485
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.485"
          tema: "Agitadores"
          descrição: "Agitador rotativo"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Hematologia"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.486
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.486"
          tema: "Cabines"
          descrição: "Cabine acústica de campo livre"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico auditivo"
          local.hospitalar: "Otorrinolaringologia"
          local.hospitalar: "Audiologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.487
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.487"
          tema: "Cromatógrafos"
          descrição: "Cromatógrafo"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Química"
          local.hospitalar: "Laboratório clínico"
          local.hospitalar: "Pesquisa"

    - Indivíduo:
        nome: EQU.488
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.488"
          tema: "Colchões"
          descrição: "Colchão térmico"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio ao paciente"
          local.hospitalar: "Internação"
          local.hospitalar: "Pediatria"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.489
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.489"
          tema: "Ecodopleres"
          descrição: "Ecodopler"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico cardiovascular"
          local.hospitalar: "Cardiologia"
          local.hospitalar: "Radiologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.490
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.FRE"
          código: "EQU.490"
          tema: "Freezeres"
          descrição: "Freezer especial"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Armazenamento laboratorial"
          local.hospitalar: "Laboratório clínico"
          local.hospitalar: "Farmácia"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.491
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.491"
          tema: "Massageadores"
          descrição: "Massageador terapêutico"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Terapia física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Reabilitação"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.492
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.REA"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de reabilitação"
          código: "EQU.492"
          tema: "Mesas"
          descrição: "Mesa ortostática elétrica"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Reabilitação física"
          local.hospitalar: "Fisioterapia"
          local.hospitalar: "Terapia ocupacional"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.493
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.CIR"
          é.pertencente.a: "Med.Instrumento"
          dispositivo.médico: "Dispositivo cirúrgico"
          código: "EQU.493"
          tema: "Microscópios"
          descrição: "Microscópio cirúrgico"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico"
          função.hospitalar: "Cirúrgico"
          local.hospitalar: "Centro cirúrgico"
          local.hospitalar: "Oftalmologia"

    - Indivíduo:
        nome: EQU.494
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.494"
          tema: "Microscópios"
          descrição: "Microscópio especular de córnea de não contato"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico oftalmológico"
          local.hospitalar: "Oftalmologia"

    - Indivíduo:
        nome: EQU.495
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.495"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.496
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          é.equipamento.médico: "EQU.RAD"
          código: "EQU.496"
          tema: "Óculoss"
          descrição: "Óculos plumbífero"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Proteção radiológica"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Odontologia"

    - Indivíduo:
        nome: EQU.497
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.497"
          tema: "Fotos"
          descrição: "Foto microscópio"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico laboratorial"
          local.hospitalar: "Laboratório clínico"
          local.hospitalar: "Pesquisa"

    - Indivíduo:
        nome: EQU.498
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.498"
          tema: "Liofilizadores"
          descrição: "Liofilizador"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Laboratorial"
          função.hospitalar: "Farmacêutico"
          local.hospitalar: "Laboratório clínico"
          local.hospitalar: "Pesquisa"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.499
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.499"
          tema: "Sistemas"
          descrição: "Sistema de ergometria"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Avaliação cardiovascular"
          local.hospitalar: "Cardiologia"
          local.hospitalar: "Fisioterapia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.500
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.ANA"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.500"
          tema: "Termômetros"
          descrição: "Termômetro digital"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico clínico"
          local.hospitalar: "Enfermagem"
          local.hospitalar: "Consultórios"

    - Indivíduo:
        nome: EQU.501
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.501"
          tema: "Sistemas"
          descrição: "Sistema de vídeo laparoscopia"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico"
          função.hospitalar: "Cirúrgico"
          local.hospitalar: "Centro cirúrgico"
          local.hospitalar: "Ginecologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.502
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.502"
          tema: "Sistemas"
          descrição: "Sistema de detecção microbial"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico laboratorial"
          local.hospitalar: "Microbiologia"
          local.hospitalar: "Laboratório clínico"

    - Indivíduo:
        nome: EQU.503
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CAR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de exame"
          código: "EQU.503"
          tema: "Carros"
          descrição: "Carro para transporte de sangue"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Apoio hemoterápico"
          local.hospitalar: "Banco de sangue"
          local.hospitalar: "Enfermagem"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.504
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.CIR"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário cirúrgico"
          código: "EQU.504"
          tema: "Mesas"
          descrição: "Mesa cirúrgica ortopédica"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Cirúrgico ortopédico"
          local.hospitalar: "Centro cirúrgico"
          local.hospitalar: "Ortopedia"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.505
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.FRE"
          código: "EQU.505"
          tema: "Refrigeradores"
          descrição: "Refrigerador para conservação de sangue"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Armazenamento hemoterápico"
          local.hospitalar: "Banco de sangue"
          local.hospitalar: "Laboratório clínico"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.506
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.506"
          tema: "Réguas"
          descrição: "Régua antropométrica"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Avaliação física"
          local.hospitalar: "Nutrição"
          local.hospitalar: "Enfermagem"

    - Indivíduo:
        nome: EQU.507
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.507"
          tema: "Sistemas"
          descrição: "Sistema de foto documentação"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio educacional"
          função.hospitalar: "Diagnóstico"
          local.hospitalar: "Ensino e treinamento"
          local.hospitalar: "Oftalmologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.508
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Código.Disponível"
          código: "EQU.508"
          tema: "Códigos disponíveis"
          descrição: "Código de equipamento SUS que está disponível para uso"
          instrumento.médico: "0"
          função.hospitalar: "Registro administrativo"
          local.hospitalar: "Sistema SUS"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.509
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.509"
          tema: "Tijolos"
          descrição: "Tijolo de chumbo"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Proteção radiológica"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Medicina nuclear"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.510
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.510"
          tema: "Vectos"
          descrição: "Vecto eletronistagmógrafo"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico vestibular"
          local.hospitalar: "Otoneurologia"
          local.hospitalar: "Neurologia"

    - Indivíduo:
        nome: EQU.511
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.médico: "EQU.RAD"
          código: "EQU.511"
          tema: "Câmaras"
          descrição: "Câmara Gama"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico nuclear"
          local.hospitalar: "Medicina nuclear"
          local.hospitalar: "Radiologia"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.512
        classe: SUS.Mobília.de.Saúde
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.mobiliário.médico: "MOB.MAC"
          é.pertencente.a: "Med.Mobília"
          mobiliário.médico: "Móbiliário de transporte de pacientes"
          código: "EQU.512"
          tema: "Macas"
          descrição: "Maca não magnética"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "1"
          instrumento.médico: "0"
          função.hospitalar: "Transporte especializado"
          local.hospitalar: "Medicina nuclear"
          local.hospitalar: "Ressonância"
          categoria.revit: "[ OST_Furniture ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcFurniture ]"

    - Indivíduo:
        nome: EQU.513
        classe: SUS.Equipamento
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.513"
          tema: "Máquinas"
          descrição: "Máquina interlock"
          equipamento.médico: "1"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio técnico"
          local.hospitalar: "Engenharia clínica"
          local.hospitalar: "Segurança"
          categoria.revit: "[ OST_MedicalEquipment ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.514
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.514"
          tema: "Sensores"
          descrição: "Sensor de corpos magnéticos"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Diagnóstico especializado"
          local.hospitalar: "Medicina nuclear"
          local.hospitalar: "Radiologia"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.515
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.geral: "EQU.GER"
          código: "EQU.515"
          tema: "Suportes"
          descrição: "Suporte de cestos"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Apoio logístico"
          local.hospitalar: "Esterilização e Central de Material"
          local.hospitalar: "Enfermagem"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.516
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          é.equipamento.médico: "EQU.RAD"
          código: "EQU.516"
          tema: "Visores"
          descrição: "Visor plumbífero"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Proteção radiológica"
          local.hospitalar: "Radiologia"
          local.hospitalar: "Odontologia"

    - Indivíduo:
        nome: EQU.517
        classe: SUS.Instrumental
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.instrumento.médico: "INS.MED"
          é.pertencente.a: "Med.Instrumento"
          código: "EQU.517"
          tema: "Aparelhos"
          descrição: "Aparelho de densitometria"
          equipamento.médico: "0"
          dispositivo.médico: "0"
          mobiliário.médico: "0"
          instrumento.médico: "1"
          função.hospitalar: "Diagnóstico ósseo"
          local.hospitalar: "Reumatologia"
          local.hospitalar: "Radiologia"

    - Indivíduo:
        nome: EQU.518
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          código: "EQU.518"
          tema: "Sistemas"
          descrição: "Sistema de recalque de reservatórios elevados"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Infraestrutura hidráulica"
          local.hospitalar: "Engenharia clínica"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

    - Indivíduo:
        nome: EQU.519
        classe: SUS.Dispositivo
        Fatos:
          é.pertencente.a: "Equipamentos.SUS"
          é.equipamento.energético: "EQU.ENE"
          código: "EQU.519"
          tema: "Subestações"
          descrição: "Subestação elétrica"
          equipamento.médico: "0"
          dispositivo.médico: "1"
          mobiliário.médico: "0"
          instrumento.médico: "0"
          função.hospitalar: "Infraestrutura energética"
          local.hospitalar: "Engenharia clínica"
          categoria.revit: "[ OST_MedicalEquipment : OST_NurseCallDevices ]"
          tipo.revit: "[ Tipo utilizado ]"
          classe.ifc: "[ IfcMedicalDevice ]"

---
