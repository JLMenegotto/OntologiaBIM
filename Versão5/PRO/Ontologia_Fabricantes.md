---
type: Fabricantes
título: Arquivo de consulta do tema Fabricantes
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 30/12/2026 15:19:54
---
```yaml

Ontologia:
  Informação:
          DataHora: "30/12/2026 15:03:41"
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

    - Classe: Acu.Compra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Acústica
      Definição:
        pt: "Fornecedor do segmento de acústica: é uma compra de produtos"
        es: "Proveedor de acústica: Es una compra de productos"
        en: "Acoustics Supplier: It is a purchase of products"
      Códigos:
        código.abnt: "[ 1S.10.75.02 ]"

    - Classe: Acu.Consultor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Acústica
      Definição:
        pt: "Fornecedor do segmento de acústica: é um consultor autônomo"
        es: "Proveedor de acústica: es consultor autónomo"
        en: "Acoustics Supplier: is a self-employed consultant"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Acu.Cotação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Acústica
      Definição:
        pt: "Fornecedor do segmento de acústica: é uma cotação de produtos"
        es: "Proveedor del segmento acústico: es un presupuesto de producto"
        en: "Acoustics segment supplier: it is a product quotation"
      Códigos:
        código.abnt: "[ 1S.10.75.01 ]"

    - Classe: Acu.Empresa.Consultora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Acústica
      Definição:
        pt: "Fornecedor do segmento de acústica: é uma empresa consultora"
        es: "Proveedor en el segmento de acústica: es una empresa de consultoría"
        en: "Supplier in the acoustics segment: it is a consulting company"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Acu.Fabricante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Acústica
      Definição:
        pt: "Fornecedor do segmento de acústica: é um fabricante de produtos"
        es: "Proveedor del segmento de acústica: es un fabricante de productos"
        en: "Acoustics Segment Supplier: is a manufacturer of products"
      Códigos:
        código.abnt: "[ 1S.70.20.04 : 1D.25.41.11 ]"

    - Classe: Acu.Fornecedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Acústica
      Definição:
        pt: "Fornecedor do segmento de acústica: é um fornecedor"
        es: "Proveedor del segmento acústico: es un proveedor"
        en: "Acoustics segment supplier: is a supplier"
      Códigos:
        código.abnt: "[ 1S.70.20 ]"

    - Classe: Acu.Projetista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Acústica
      Definição:
        pt: "Fornecedor do segmento de acústica: é um Projetista ou Empresa de projeto"
        es: "Proveedor de acústica: es una empresa de diseño o diseño"
        en: "Acoustics Supplier: is a Designer or Design Company"
      Códigos:
        código.abnt: "[ 1S.50 ]"

    - Classe: Acu.Serviço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Acústica
      Definição:
        pt: "Fornecedor do segmento de acústica: é um serviço"
        es: "Proveedor de acústica: Es un servicio"
        en: "Acoustics Supplier: It's a Service"
      Códigos:
        código.abnt: "[ 1S.80.25 ]"

    - Classe: Acu.Vendedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Acústica
      Definição:
        pt: "Fornecedor do segmento de acústica: é uma venda de produtos"
        es: "Proveedor en el segmento de acústica: es una venta de productos"
        en: "Supplier in the acoustics segment: it is a sale of products"
      Códigos:
        código.abnt: "[ 1S.10.75.03 ]"

    - Classe: Arq.Compra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Arquitetura
      Definição:
        pt: "Fornecedor do segmento de arquitetura: é uma compra de produtos"
        es: "Proveedor de arquitectura: Es una compra de productos"
        en: "Architecture Vendor: It's a purchase of products"
      Códigos:
        código.abnt: "[ 1S.10.75.02 ]"

    - Classe: Arq.Consultor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Arquitetura
      Definição:
        pt: "Fornecedor do segmento de arquitetura: é um consultor autônomo"
        es: "Proveedor de arquitectura: es consultor autónomo"
        en: "Architecture Vendor: is a self-employed consultant"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Arq.Cotação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Arquitetura
      Definição:
        pt: "Fornecedor do segmento de arquitetura: é uma venda de produtos"
        es: "Proveedor de arquitectura: es una cotización de producto"
        en: "Architecture Vendor: This is a product quotation"
      Códigos:
        código.abnt: "[ 1S.10.75.01 ]"

    - Classe: Arq.Empresa.Consultora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Arquitetura
      Definição:
        pt: "Fornecedor do segmento de arquitetura: é uma empresa consultora"
        es: "Proveedor en el segmento de arquitectura: es una empresa de consultoría"
        en: "Supplier in the architecture segment: it is a consulting company"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Arq.Fabricante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Arquitetura
      Definição:
        pt: "Fornecedor do segmento de arquitetura: é um fabricante de produtos"
        es: "Proveedor de arquitectura: es un fabricante de productos"
        en: "Architecture Vendor: is a manufacturer of products"
      Códigos:
        código.abnt: "[ 1S.70.20.04 : 1D.25.41.11 ]"

    - Classe: Arq.Fornecedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Arquitetura
      Definição:
        pt: "Fornecedor do segmento de arquitetura: é um fornecedor"
        es: "Proveedor de arquitectura: es un proveedor"
        en: "Architecture Vendor: is a vendor"
      Códigos:
        código.abnt: "[ 1S.70.20 ]"

    - Classe: Arq.Projetista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Arquitetura
      Definição:
        pt: "Fornecedor do segmento de arquitetura: é um Projetista ou Empresa de projeto"
        es: "Proveedor de Arquitectura: es una empresa de diseñador o diseño"
        en: "Architecture Vendor: is a Designer or Design Company"
      Códigos:
        código.abnt: "[ 1S.50 : 1D.21.11 ]"

    - Classe: Arq.Serviço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Arquitetura
      Definição:
        pt: "Fornecedor do segmento de arquitetura: é um serviço"
        es: "Proveedor de arquitectura: Es un servicio"
        en: "Architecture Vendor: It's a service"
      Códigos:
        código.abnt: "[ 1S.80.25 ]"

    - Classe: Arq.Vendedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Arquitetura
      Definição:
        pt: "Fornecedor do segmento de arquitetura: é uma venda de produtos"
        es: "Proveedor de arquitectura: Es una venta de producto"
        en: "Architecture Vendor: It's a product sale"
      Códigos:
        código.abnt: "[ 1S.10.75.03 ]"

    - Classe: Est.Compra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Estrutura
      Definição:
        pt: "Fornecedor do segmento de estrutura: é uma compra de produtos"
        es: "Proveedor en el segmento estructural: es una compra de productos"
        en: "Supplier in the structure segment: it is a purchase of products"
      Códigos:
        código.abnt: "[ 1S.10.75.02 ]"

    - Classe: Est.Consultor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Estrutura
      Definição:
        pt: "Fornecedor do segmento de estrutura: é um consultor autônomo"
        es: "Proveedor del segmento de estructura: es consultor autónomo"
        en: "Structure segment supplier: is a self-employed consultant"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Est.Cotação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Estrutura
      Definição:
        pt: "Fornecedor do segmento de estrutura: é uma cotação de produtos"
        es: "Proveedor de segmento estructural: es una cotización de producto"
        en: "Structure segment supplier: it is a product quotation"
      Códigos:
        código.abnt: "[ 1S.10.75.01 ]"

    - Classe: Est.Empresa.Consultora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Estrutura
      Definição:
        pt: "Fornecedor do segmento de estrutura: é uma empresa consultora"
        es: "Proveedor del segmento de estructuras: es una empresa de consultoría"
        en: "Supplier of the structure segment: it is a consulting company"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Est.Fabricante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Estrutura
      Definição:
        pt: "Fornecedor do segmento de estrutura: é um fabricante de produtos"
        es: "Proveedor del segmento de estructuras: es un fabricante de productos"
        en: "Supplier of the structure segment: it is a manufacturer of products"
      Códigos:
        código.abnt: "[ 1S.70.20.04 : 1D.25.41.11 ]"

    - Classe: Est.Fornecedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Estrutura
      Definição:
        pt: "Fornecedor do segmento de estrutura: é um fornecedor"
        es: "Proveedor del segmento de estructura: es un proveedor"
        en: "Structure segment supplier: is a supplier"
      Códigos:
        código.abnt: "[ 1S.70.20 ]"

    - Classe: Est.Projetista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Estrutura
      Definição:
        pt: "Fornecedor do segmento de estrutura: é um Projetista ou Empresa de projeto"
        es: "Proveedor en el segmento de estructuras: es un diseñador o empresa de diseño"
        en: "Supplier in the structure segment: is a Designer or Design Company"
      Códigos:
        código.abnt: "[ 1S.50 : 1D.21.31.11 ]"

    - Classe: Est.Serviço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Estrutura
      Definição:
        pt: "Fornecedor do segmento de estrutura: é um serviço"
        es: "Proveedor de segmento estructural: es un servicio"
        en: "Structure segment supplier: it is a service"
      Códigos:
        código.abnt: "[ 1S.80.25 ]"

    - Classe: Est.Vendedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Estrutura
      Definição:
        pt: "Fornecedor do segmento de estrutura: é uma venda de produtos"
        es: "Proveedor del segmento estructural: es una venta de productos"
        en: "Structure segment supplier: it is a sale of products"
      Códigos:
        código.abnt: "[ 1S.10.75.03 ]"

    - Classe: Geo.Compra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Geotécnica
      Definição:
        pt: "Fornecedor do segmento de geotécnica: é uma compra de produtos"
        es: "Proveedor del segmento geotécnico: es una compra de productos"
        en: "Geotechnical segment supplier: it is a purchase of products"
      Códigos:
        código.abnt: "[ 1S.10.75.02 ]"

    - Classe: Geo.Consultor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Geotécnica
      Definição:
        pt: "Fornecedor do segmento de geotécnica: é um consultor autônomo"
        es: "Proveedor geotécnico: es consultor autónomo"
        en: "Geotechnical Supplier: is a self-employed consultant"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Geo.Cotação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Geotécnica
      Definição:
        pt: "Fornecedor do segmento de geotécnica: é uma cotação de produtos"
        es: "Proveedor del segmento geotécnico: es una cotización de producto"
        en: "Geotechnical segment supplier: it is a product quotation"
      Códigos:
        código.abnt: "[ 1S.10.75.01 ]"

    - Classe: Geo.Empresa.Consultora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Geotécnica
      Definição:
        pt: "Fornecedor do segmento de geotécnica: é uma empresa consultora"
        es: "Proveedor en el segmento geotécnico: es una empresa de consultoría"
        en: "Supplier in the geotechnical segment: it is a consulting company"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Geo.Fabricante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Geotécnica
      Definição:
        pt: "Fornecedor do segmento de geotécnica: é um fabricante de produtos"
        es: "Proveedor del segmento geotécnico: es fabricante de"
        en: "Geotechnical Segment Supplier: is a manufacturer of"
      Códigos:
        código.abnt: "[ 1S.70.20.04 : 1D.25.41.11 ]"

    - Classe: Geo.Fornecedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Geotécnica
      Definição:
        pt: "Fornecedor do segmento de geotécnica: é um fornecedor"
        es: "Proveedor del segmento geotécnico: es un proveedor"
        en: "Geotechnical Segment Supplier: is a supplier"
      Códigos:
        código.abnt: "[ 1S.70.20 ]"

    - Classe: Geo.Projetista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Geotécnica
      Definição:
        pt: "Fornecedor do segmento de geotécnica: é um Projetista ou Empresa de projeto"
        es: "Proveedor del segmento geotécnico: es una empresa de diseño o diseñador"
        en: "Geotechnical Segment Supplier: is a Designer or Design Company"
      Códigos:
        código.abnt: "[ 1S.50 : 1D.21.31.11 ]"

    - Classe: Geo.Serviço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Geotécnica
      Definição:
        pt: "Fornecedor do segmento de geotécnica: é um serviço"
        es: "Proveedor geotécnico: es un servicio"
        en: "Geotechnical Supplier: It's a Service"
      Códigos:
        código.abnt: "[ 1S.80.25 ]"

    - Classe: Geo.Vendedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Geotécnica
      Definição:
        pt: "Fornecedor do segmento de geotécnica: é uma venda de produtos"
        es: "Proveedor del segmento geotécnico: Es una venta de productos"
        en: "Geotechnical Segment Supplier: It is a sale of products"
      Códigos:
        código.abnt: "[ 1S.10.75.03 ]"

    - Classe: Ger.Compra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Geral
      Definição:
        pt: "Fornecedor do segmento geral: é uma compra de produtos"
        es: "Proveedor del segmento general: es una compra de productos"
        en: "General segment supplier: it is a purchase of products"
      Códigos:
        código.abnt: "[ 1S.10.75.02 ]"

    - Classe: Ger.Consultor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Geral
      Definição:
        pt: "Fornecedor do segmento geral: é um consultor autônomo"
        es: "Proveedor del segmento general: es un consultor autónomo"
        en: "General segment supplier: is a self-employed consultant"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Ger.Cotação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Geral
      Definição:
        pt: "Fornecedor do segmento geral: é uma cotação de produtos"
        es: "Proveedor de segmento general: es una cotización de producto"
        en: "General Segment Supplier: This is a product quotation"
      Códigos:
        código.abnt: "[ 1S.10.75.01 ]"

    - Classe: Ger.Empresa.Consultora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Geral
      Definição:
        pt: "Fornecedor do segmento geral: é uma empresa consultora"
        es: "Proveedor de segmento general: es una empresa de consultoría"
        en: "General segment supplier: it is a consulting company"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Ger.Fabricante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Geral
      Definição:
        pt: "Fornecedor do segmento geral: é um fabricante de produtos"
        es: "Proveedor del segmento general: es un fabricante de productos"
        en: "General segment supplier: is a manufacturer of products"
      Códigos:
        código.abnt: "[ 1S.70.20.04 : 1D.25.41.11 ]"

    - Classe: Ger.Fornecedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Geral
      Definição:
        pt: "Fornecedor do segmento geral: é um fornecedor"
        es: "Proveedor del segmento general: es un proveedor"
        en: "General segment supplier: is a supplier"
      Códigos:
        código.abnt: "[ 1S.70.20 ]"

    - Classe: Ger.Projetista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Geral
      Definição:
        pt: "Fornecedor do segmento geral: é um Projetista ou Empresa de projeto"
        es: "Proveedor del segmento general: es una empresa de diseño o diseñador"
        en: "General Segment Supplier: is a Designer or Design Company"
      Códigos:
        código.abnt: "[ 1S.50 ]"

    - Classe: Ger.Serviço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Geral
      Definição:
        pt: "Fornecedor do segmento geral: é um serviço"
        es: "Proveedor del segmento general: Es un servicio"
        en: "General Segment Supplier: It is a service"
      Códigos:
        código.abnt: "[ 1S.80.25 ]"

    - Classe: Ger.Vendedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Geral
      Definição:
        pt: "Fornecedor do segmento geral: é uma venda de produtos"
        es: "Proveedor del segmento general: es una venta de productos"
        en: "General segment supplier: it is a sale of products"
      Códigos:
        código.abnt: "[ 1S.10.75.03 ]"

    - Classe: Hos.Compra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Hospitalar
      Definição:
        pt: "Fornecedor do segmento hospitalar: é uma compra de produtos"
        es: "Proveedor del segmento hospitalario: es una compra de productos"
        en: "Hospital segment supplier: it is a purchase of products"
      Códigos:
        código.abnt: "[ 1S.10.75.02 ]"

    - Classe: Hos.Consultor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Hospitalar
      Definição:
        pt: "Fornecedor do segmento hospitalar: é um consultor autônomo"
        es: "Proveedor del segmento hospitalario: es consultor autónomo"
        en: "Hospital Segment Supplier: is a self-employed consultant"
      Códigos:
        código.abnt: "[ 1S.90.45 : 1D.21.99.22.11 ]"

    - Classe: Hos.Cotação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Hospitalar
      Definição:
        pt: "Fornecedor do segmento hospitalar: é uma cotação de produtos"
        es: "Proveedor del segmento hospitalario: es una cotización de producto"
        en: "Hospital segment supplier: it is a product quotation"
      Códigos:
        código.abnt: "[ 1S.10.75.01 ]"

    - Classe: Hos.Empresa.Consultora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Hospitalar
      Definição:
        pt: "Fornecedor do segmento hospitalar: é uma empresa consultora"
        es: "Proveedor en el segmento hospitalario: es una empresa de consultoría"
        en: "Supplier in the hospital segment: it is a consulting company"
      Códigos:
        código.abnt: "[ 1S.90.45 : 1D.21.99.22.11 ]"

    - Classe: Hos.Fabricante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Hospitalar
      Definição:
        pt: "Fornecedor do segmento hospitalar: é um fabricante de produtos"
        es: "Proveedor en el segmento hospitalario: es un fabricante de productos"
        en: "Supplier in the hospital segment: it is a manufacturer of products"
      Códigos:
        código.abnt: "[ 1S.70.20.04 : 1D.25.41.11 ]"

    - Classe: Hos.Fornecedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Hospitalar
      Definição:
        pt: "Fornecedor do segmento hospitalar: é um fornecedor"
        es: "Proveedor del segmento hospitalario: es un proveedor"
        en: "Hospital Segment Supplier: is a supplier"
      Códigos:
        código.abnt: "[ 1S.70.20 ]"

    - Classe: Hos.Projetista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Hospitalar
      Definição:
        pt: "Fornecedor do segmento hospitalar: é um Projetista ou Empresa de projeto"
        es: "Proveedor en el segmento hospitalario: es una empresa de diseñador o diseño"
        en: "Supplier in the hospital segment: is a Designer or Design Company"
      Códigos:
        código.abnt: "[ 1S.50 : 1D.21.99.22.11 ]"

    - Classe: Hos.Serviço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Hospitalar
      Definição:
        pt: "Fornecedor do segmento hospitalar: é um serviço"
        es: "Proveedor en el segmento hospitalario: es un servicio"
        en: "Supplier in the hospital segment: it is a service"
      Códigos:
        código.abnt: "[ 1S.80.25 : 1D.21.99.22.11 ]"

    - Classe: Hos.Vendedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Hospitalar
      Definição:
        pt: "Fornecedor do segmento hospitalar: é uma venda de produtos"
        es: "Proveedor en el segmento hospitalario: es una venta de productos"
        en: "Supplier in the hospital segment: it is a sale of products"
      Códigos:
        código.abnt: "[ 1S.10.75.03 ]"

    - Classe: Ilu.Compra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Iluminação
      Definição:
        pt: "Fornecedor do segmento de iluminação: é uma compra de produtos"
        es: "Proveedor del segmento de iluminación: es una compra de productos"
        en: "Lighting segment supplier: it is a purchase of products"
      Códigos:
        código.abnt: "[ 1S.10.75.02 ]"

    - Classe: Ilu.Consultor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Iluminação
      Definição:
        pt: "Fornecedor do segmento de iluminação: é um consultor autônomo"
        es: "Proveedor del segmento de iluminación: es consultor autónomo"
        en: "Lighting Segment Supplier: is a self-employed consultant"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Ilu.Cotação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Iluminação
      Definição:
        pt: "Fornecedor do segmento de iluminação: é uma cotação de produtos"
        es: "Proveedor del segmento de iluminación: es un presupuesto de producto"
        en: "Lighting Segment Supplier: It is a product quotation"
      Códigos:
        código.abnt: "[ 1S.10.75.01 ]"

    - Classe: Ilu.Empresa.Consultora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Iluminação
      Definição:
        pt: "Fornecedor do segmento de iluminação: é uma empresa consultora"
        es: "Proveedor en el segmento de iluminación: es una empresa de consultoría"
        en: "Supplier in the lighting segment: it is a consulting company"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Ilu.Fabricante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Iluminação
      Definição:
        pt: "Fornecedor do segmento de iluminação: é um fabricante de produtos"
        es: "Proveedor del segmento de iluminación: es un fabricante de productos"
        en: "Lighting Segment Supplier: is a manufacturer of products"
      Códigos:
        código.abnt: "[ 1S.70.20.04 : 1D.25.41.11 ]"

    - Classe: Ilu.Fornecedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Iluminação
      Definição:
        pt: "Fornecedor do segmento de iluminação: é um fornecedor"
        es: "Proveedor del segmento de iluminación: es un proveedor"
        en: "Lighting segment supplier: is a supplier"
      Códigos:
        código.abnt: "[ 1S.70.20 ]"

    - Classe: Ilu.Projetista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Iluminação
      Definição:
        pt: "Fornecedor do segmento de iluminação: é um Projetista ou Empresa de projeto"
        es: "Proveedor del segmento de iluminación: es una empresa de diseño o diseñador"
        en: "Lighting Segment Supplier: is a Designer or Design Company"
      Códigos:
        código.abnt: "[ 1S.50 ]"

    - Classe: Ilu.Serviço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Iluminação
      Definição:
        pt: "Fornecedor do segmento de iluminação: é um serviço"
        es: "Proveedor del segmento de iluminación: es un servicio"
        en: "Lighting Segment Supplier: It's a Service"
      Códigos:
        código.abnt: "[ 1S.80.25 ]"

    - Classe: Ilu.Vendedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Iluminação
      Definição:
        pt: "Fornecedor do segmento de iluminação: é uma venda de produtos"
        es: "Proveedor del segmento de iluminación: Es una venta de productos"
        en: "Lighting Segment Supplier: It is a sale of products"
      Códigos:
        código.abnt: "[ 1S.10.75.03 ]"

    - Classe: Ino.Compra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Inovação
      Definição:
        pt: "Fornecedor do segmento de inovação: é uma compra de produtos"
        es: "Proveedor del segmento de innovación: Es una compra de productos"
        en: "Innovation Segment Supplier: It is a purchase of products"
      Códigos:
        código.abnt: "[ 1S.10.75.02 ]"

    - Classe: Ino.Consultor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Inovação
      Definição:
        pt: "Fornecedor do segmento de inovação: é um consultor autônomo"
        es: "Proveedor de segmento de innovación: es consultor autónomo"
        en: "Innovation Segment Provider: is a self-employed consultant"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Ino.Cotação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Inovação
      Definição:
        pt: "Fornecedor do segmento de inovação: é uma cotação de produtos"
        es: "Proveedor del segmento de innovación: es una cotización de producto"
        en: "Innovation Segment Supplier: It is a product quotation"
      Códigos:
        código.abnt: "[ 1S.10.75.01 ]"

    - Classe: Ino.Empresa.Consultora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Inovação
      Definição:
        pt: "Fornecedor do segmento de inovação: é uma empresa consultora"
        es: "Proveedor del segmento de innovación: es una empresa de consultoría"
        en: "Supplier of the innovation segment: it is a consulting company"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Ino.Fabricante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Inovação
      Definição:
        pt: "Fornecedor do segmento de inovação: é um fabricante de produtos"
        es: "Proveedor del segmento de innovación: es un fabricante de productos"
        en: "Innovation Segment Supplier: is a manufacturer of products"
      Códigos:
        código.abnt: "[ 1S.70.20.04 : 1D.25.41.11 ]"

    - Classe: Ino.Fornecedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Inovação
      Definição:
        pt: "Fornecedor do segmento de inovação: é um fornecedor"
        es: "Proveedor del segmento de innovación: es un proveedor"
        en: "Innovation Segment Supplier: is a supplier"
      Códigos:
        código.abnt: "[ 1S.70.20 ]"

    - Classe: Ino.Projetista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Inovação
      Definição:
        pt: "Fornecedor do segmento de inovação: é um Projetista ou Empresa de projeto"
        es: "Proveedor del segmento de innovación: es una empresa de diseño o diseñador"
        en: "Innovation Segment Supplier: is a Designer or Design Company"
      Códigos:
        código.abnt: "[ 1S.50 ]"

    - Classe: Ino.Serviço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Inovação
      Definição:
        pt: "Fornecedor do segmento de inovação: é um serviço"
        es: "Proveedor de Innovación: Es un Servicio"
        en: "Innovation Supplier: It's a Service"
      Códigos:
        código.abnt: "[ 1S.80.25 ]"

    - Classe: Ino.Vendedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Inovação
      Definição:
        pt: "Fornecedor do segmento de inovação: é uma venda de produtos"
        es: "Proveedor del segmento de innovación: es una venta de productos"
        en: "Supplier of the innovation segment: it is a sale of products"
      Códigos:
        código.abnt: "[ 1S.10.75.03 ]"

    - Classe: Ins.Compra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Instalações
      Definição:
        pt: "Fornecedor do segmento de instalações: é uma compra de produtos"
        es: "Proveedor del segmento de instalaciones: es una compra de productos"
        en: "Facilities segment supplier: it is a purchase of products"
      Códigos:
        código.abnt: "[ 1S.10.75.02 ]"

    - Classe: Ins.Consultor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Instalações
      Definição:
        pt: "Fornecedor do segmento de instalações: é um consultor autônomo"
        es: "Proveedor del segmento de instalaciones: es consultor autónomo"
        en: "Facilities Segment Provider: is a self-employed consultant"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Ins.Cotação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Instalações
      Definição:
        pt: "Fornecedor do segmento de instalações: é uma cotação de produtos"
        es: "Proveedor del segmento de instalaciones: es una cotización del producto"
        en: "Facility Segment Supplier: This is a product quote"
      Códigos:
        código.abnt: "[ 1S.10.75.01 ]"

    - Classe: Ins.Empresa.Consultora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Instalações
      Definição:
        pt: "Fornecedor do segmento de instalações: é uma empresa consultora"
        es: "Proveedor en el segmento de instalaciones: es una empresa de consultoría"
        en: "Supplier in the facilities segment: it is a consulting company"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Ins.Fabricante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Instalações
      Definição:
        pt: "Fornecedor do segmento de instalações: é um fabricante de produtos"
        es: "Proveedor en el segmento de instalación: es un fabricante de productos"
        en: "Supplier in the installation segment: is a manufacturer of products"
      Códigos:
        código.abnt: "[ 1S.70.20.04 : 1D.25.41.11 ]"

    - Classe: Ins.Fornecedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Instalações
      Definição:
        pt: "Fornecedor do segmento de instalações: é um fornecedor"
        es: "Proveedor del segmento de instalaciones: es un proveedor"
        en: "Facilities Segment Supplier: is a supplier"
      Códigos:
        código.abnt: "[ 1S.70.20 ]"

    - Classe: Ins.Projetista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Instalações
      Definição:
        pt: "Fornecedor do segmento de instalações: é um Projetista ou Empresa de projeto"
        es: "Proveedor del segmento de instalación: es un diseñador o empresa de diseño"
        en: "Installation Segment Supplier: is a Designer or Design Company"
      Códigos:
        código.abnt: "[ 1S.50 : 1D.21.31.11 ]"

    - Classe: Ins.Serviço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Instalações
      Definição:
        pt: "Fornecedor do segmento de instalações: é um serviço"
        es: "Proveedor de Segmento de Instalaciones: Es un Servicio"
        en: "Facilities Segment Provider: It's a Service"
      Códigos:
        código.abnt: "[ 1S.80.25 ]"

    - Classe: Ins.Vendedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Instalações
      Definição:
        pt: "Fornecedor do segmento de instalações: é uma venda de produtos"
        es: "Proveedor en el segmento de instalaciones: es una venta de productos"
        en: "Supplier in the facilities segment: it is a sale of products"
      Códigos:
        código.abnt: "[ 1S.10.75.03 ]"

    - Classe: Lab.Compra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Laboratorial
      Definição:
        pt: "Fornecedor do segmento de laboratorial: é uma compra de produtos"
        es: "Proveedor en el segmento de laboratorio: es una compra de productos"
        en: "Supplier in the laboratory segment: it is a purchase of products"
      Códigos:
        código.abnt: "[ 1S.10.75.02 ]"

    - Classe: Lab.Consultor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Laboratorial
      Definição:
        pt: "Fornecedor do segmento de laboratorial: é um consultor autônomo"
        es: "Proveedor de segmento de laboratorio: es consultor autónomo"
        en: "Laboratory Segment Supplier: is a self-employed consultant"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Lab.Cotação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Laboratorial
      Definição:
        pt: "Fornecedor do segmento de laboratorial: é uma cotação de produtos"
        es: "Proveedor del segmento de laboratorio: es una cotización de producto"
        en: "Laboratory segment supplier: it is a product quotation"
      Códigos:
        código.abnt: "[ 1S.10.75.01 ]"

    - Classe: Lab.Empresa.Consultora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Laboratorial
      Definição:
        pt: "Fornecedor do segmento de laboratorial: é uma empresa consultora"
        es: "Proveedor en el segmento de laboratorios: es una empresa de consultoría"
        en: "Supplier in the laboratory segment: it is a consulting company"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Lab.Fabricante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Laboratorial
      Definição:
        pt: "Fornecedor do segmento de laboratorial: é um fabricante de produtos"
        es: "Proveedor del segmento de laboratorio: es un fabricante de productos"
        en: "Supplier of the laboratory segment: it is a manufacturer of products"
      Códigos:
        código.abnt: "[ 1S.70.20.04 : 1D.25.41.11 ]"

    - Classe: Lab.Fornecedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Laboratorial
      Definição:
        pt: "Fornecedor do segmento de laboratorial: é um fornecedor"
        es: "Proveedor en el segmento de laboratorio: es un proveedor"
        en: "Supplier in the laboratory segment: is a supplier"
      Códigos:
        código.abnt: "[ 1S.70.20 ]"

    - Classe: Lab.Projetista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Laboratorial
      Definição:
        pt: "Fornecedor do segmento de laboratorial: é um Projetista ou Empresa de projeto"
        es: "Proveedor del segmento de laboratorio: es una empresa de diseño o diseñador"
        en: "Laboratory Segment Supplier: is a Designer or Design Company"
      Códigos:
        código.abnt: "[ 1S.50 ]"

    - Classe: Lab.Serviço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Laboratorial
      Definição:
        pt: "Fornecedor do segmento de laboratorial: é um serviço"
        es: "Proveedor en el segmento de laboratorio: es un servicio"
        en: "Supplier in the laboratory segment: it is a service"
      Códigos:
        código.abnt: "[ 1S.80.25 ]"

    - Classe: Lab.Vendedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.Laboratorial
      Definição:
        pt: "Fornecedor do segmento de laboratorial: é uma venda de produtos"
        es: "Proveedor del segmento de laboratorio: es una venta de productos"
        en: "Supplier of the laboratory segment: it is a sale of products"
      Códigos:
        código.abnt: "[ 1S.10.75.03 ]"

    - Classe: Mec.Compra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Mecânica
      Definição:
        pt: "Fornecedor do segmento de equipamentos mecânicos: é uma compra de produtos"
        es: "Proveedor en el segmento de equipos mecánicos: es una compra de productos"
        en: "Supplier in the mechanical equipment segment: it is a purchase of products"
      Códigos:
        código.abnt: "[ 1S.10.75.02 ]"

    - Classe: Mec.Consultor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Mecânica
      Definição:
        pt: "Fornecedor do segmento de equipamentos mecânicos: é um consultor autônomo"
        es: "Proveedor en el segmento de equipos mecánicos: es consultor autónomo"
        en: "Supplier in the mechanical equipment segment: is a self-employed consultant"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Mec.Cotação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Mecânica
      Definição:
        pt: "Fornecedor do segmento de equipamentos mecânicos: é uma cotação de produtos"
        es: "Proveedor del segmento de equipos mecánicos: es un presupuesto de producto"
        en: "Mechanical Equipment Segment Supplier: It is a product quotation"
      Códigos:
        código.abnt: "[ 1S.10.75.01 ]"

    - Classe: Mec.Empresa.Consultora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Mecânica
      Definição:
        pt: "Fornecedor do segmento de equipamentos mecânicos: é uma empresa consultora"
        es: "Proveedor en el segmento de equipos mecánicos: es una empresa de consultoría"
        en: "Supplier in the mechanical equipment segment: it is a consulting company"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Mec.Fabricante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Mecânica
      Definição:
        pt: "Fornecedor do segmento de equipamentos mecânicos: é um fabricante de produtos"
        es: "Proveedor en el segmento de equipos mecánicos: es un fabricante de productos"
        en: "Supplier in the mechanical equipment segment: it is a manufacturer of products"
      Códigos:
        código.abnt: "[ 1S.70.20.04 : 1D.25.41.11 ]"

    - Classe: Mec.Fornecedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Mecânica
      Definição:
        pt: "Fornecedor do segmento de equipamentos mecânicos: é um fornecedor"
        es: "Proveedor en el segmento de equipos mecánicos: es un proveedor"
        en: "Supplier in the mechanical equipment segment: it is a supplier"
      Códigos:
        código.abnt: "[ 1S.70.20 ]"

    - Classe: Mec.Projetista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Mecânica
      Definição:
        pt: "Fornecedor do segmento de equipamentos mecânicos: é um Projetista ou Empresa de projeto"
        es: "Proveedor en el segmento de equipos mecánicos: es una empresa de diseño o diseñador"
        en: "Supplier in the mechanical equipment segment: is a Designer or Design Company"
      Códigos:
        código.abnt: "[ 1S.50 : 1D.21.31.17 ]"

    - Classe: Mec.Serviço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Mecânica
      Definição:
        pt: "Fornecedor do segmento de equipamentos mecânicos: é um serviço"
        es: "Proveedor en el segmento de equipos mecánicos: es un servicio"
        en: "Supplier in the mechanical equipment segment: it is a service"
      Códigos:
        código.abnt: "[ 1S.80.25 ]"

    - Classe: Mec.Vendedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Mecânica
      Definição:
        pt: "Fornecedor do segmento de equipamentos mecânicos: é uma venda de produtos"
        es: "Proveedor en el segmento de equipos mecánicos: se trata de una venta de productos"
        en: "Supplier in the mechanical equipment segment: it is a sale of products"
      Códigos:
        código.abnt: "[ 1S.10.75.03 ]"

    - Classe: Mob.Compra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Mobiliário
      Definição:
        pt: "Fornecedor do segmento de mobiliário: é uma compra de produtos"
        es: "Proveedor de muebles: es una compra de productos"
        en: "Furniture supplier: it is a purchase of products"
      Códigos:
        código.abnt: "[ 1S.10.75.02 ]"

    - Classe: Mob.Consultor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Mobiliário
      Definição:
        pt: "Fornecedor do segmento de mobiliário: é um consultor autônomo"
        es: "Proveedor de muebles: es un consultor autónomo"
        en: "Furniture supplier: is a self-employed consultant"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Mob.Cotação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Mobiliário
      Definição:
        pt: "Fornecedor do segmento de mobiliário: é uma cotação de produtos"
        es: "Proveedor del segmento de muebles: es una cotización de productos"
        en: "Furniture segment supplier: it is a quotation of products"
      Códigos:
        código.abnt: "[ 1S.10.75.01 ]"

    - Classe: Mob.Empresa.Consultora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Mobiliário
      Definição:
        pt: "Fornecedor do segmento de mobiliário: é uma empresa consultora"
        es: "Proveedor del segmento de muebles: es una empresa de consultoría"
        en: "Supplier of the furniture segment: it is a consulting company"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Mob.Fabricante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Mobiliário
      Definição:
        pt: "Fornecedor do segmento de mobiliário: é um fabricante de produtos"
        es: "Proveedor del segmento de muebles: es un fabricante de productos"
        en: "Furniture segment supplier: is a manufacturer of products"
      Códigos:
        código.abnt: "[ 1S.70.20.04 : 1D.25.41.11 ]"

    - Classe: Mob.Fornecedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Mobiliário
      Definição:
        pt: "Fornecedor do segmento de mobiliário: é um fornecedor"
        es: "Proveedor de muebles: es un proveedor"
        en: "Furniture Supplier: is a supplier"
      Códigos:
        código.abnt: "[ 1S.70.20 ]"

    - Classe: Mob.Projetista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Mobiliário
      Definição:
        pt: "Fornecedor do segmento de mobiliário: é um Projetista ou Empresa de projeto"
        es: "Proveedor de muebles: es una empresa de diseñador o diseño"
        en: "Furniture Supplier: is a Designer or Design Company"
      Códigos:
        código.abnt: "[ 1S.50 ]"

    - Classe: Mob.Serviço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Mobiliário
      Definição:
        pt: "Fornecedor do segmento de mobiliário: é um serviço"
        es: "Proveedor de muebles: es un servicio"
        en: "Furniture supplier: it is a service"
      Códigos:
        código.abnt: "[ 1S.80.25 ]"

    - Classe: Mob.Vendedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Mobiliário
      Definição:
        pt: "Fornecedor do segmento de mobiliário: é uma venda de produtos"
        es: "Proveedor de muebles: Es una venta de productos"
        en: "Furniture Supplier: It is a sale of products"
      Códigos:
        código.abnt: "[ 1S.10.75.03 ]"

    - Classe: Tel.Compra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Telecom
      Definição:
        pt: "Fornecedor do segmento de telecom: é uma compra de produtos"
        es: "Proveedor de telecomunicaciones: es una compra de productos"
        en: "Telecom supplier: it is a purchase of products"
      Códigos:
        código.abnt: "[ 1S.10.75.02 ]"

    - Classe: Tel.Consultor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Telecom
      Definição:
        pt: "Fornecedor do segmento de telecom: é um consultor autônomo"
        es: "Proveedor de telecomunicaciones: es consultor autónomo"
        en: "Telecom supplier: is a self-employed consultant"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Tel.Cotação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Telecom
      Definição:
        pt: "Fornecedor do segmento de telecom: é uma cotação de produtos"
        es: "Proveedor del segmento de telecomunicaciones: es una cotización de producto"
        en: "Telecom Segment Supplier: It is a product quotation"
      Códigos:
        código.abnt: "[ 1S.10.75.01 ]"

    - Classe: Tel.Empresa.Consultora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Telecom
      Definição:
        pt: "Fornecedor do segmento de telecom: é uma empresa consultora"
        es: "Proveedor de telecomunicaciones: es una empresa de consultoría"
        en: "Telecom supplier: it is a consulting company"
      Códigos:
        código.abnt: "[ 1S.90.45 ]"

    - Classe: Tel.Fabricante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Telecom
      Definição:
        pt: "Fornecedor do segmento de telecom: é um fabricante de produtos"
        es: "Proveedor del segmento de telecomunicaciones: es un fabricante de productos de telecomunicaciones"
        en: "Telecom Segment Supplier: is a manufacturer of telecom products"
      Códigos:
        código.abnt: "[ 1S.70.20.04 : 1D.25.41.11 ]"

    - Classe: Tel.Fornecedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Telecom
      Definição:
        pt: "Fornecedor do segmento de telecom: é um fornecedor"
        es: "Proveedor del segmento de telecomunicaciones: es un proveedor"
        en: "Telecom Segment Supplier: is a supplier"
      Códigos:
        código.abnt: "[ 1S.70.20 ]"

    - Classe: Tel.Projetista
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Telecom
      Definição:
        pt: "Fornecedor do segmento de telecom: é um Projetista ou Empresa de projeto"
        es: "Proveedor del segmento de telecomunicaciones: es una empresa de diseño o diseñador"
        en: "Telecom Segment Supplier: is a Designer or Design Company"
      Códigos:
        código.abnt: "[ 1S.50 ]"

    - Classe: Tel.Serviço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Telecom
      Definição:
        pt: "Fornecedor do segmento de telecom: é um serviço"
        es: "Proveedor del segmento de telecomunicaciones: Es un servicio"
        en: "Telecom Segment Supplier: It's a Service"
      Códigos:
        código.abnt: "[ 1S.80.25 ]"

    - Classe: Tel.Vendedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecedores
        Niv3: Segmentos.dos.Profissionais
        Niv4: Segmento.de.Telecom
      Definição:
        pt: "Fornecedor do segmento de telecom: é uma venda de produtos"
        es: "Proveedor del segmento de telecomunicaciones: es una venta de productos"
        en: "Telecom segment supplier: it is a sale of products"
      Códigos:
        código.abnt: "[ 1S.10.75.03 ]"

    - Classe: Produto.de.Geotécnica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de geotécnica"
        es: "Es un producto o elemento del segmento geotécnico"
        en: "It is a product or element of the geotechnical segment"
      Códigos:
        código.abnt: "[ 3E.02 ]"

    - Classe: Produto.de.Obra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de canteiro de obra"
        es: "Es un producto o elemento del segmento de obra"
        en: "It is a product or element of the construction site segment"
      Códigos:
        código.abnt: "[ 3E.04 ]"

    - Classe: Produto.de.Drenagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de drenagem"
        es: "Es un producto o elemento del segmento de drenaje"
        en: "It is a product or element of the drainage segment"
      Códigos:
        código.abnt: "[ 3E.06 ]"

    - Classe: Produto.de.Tráfego
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de tráfego e pavimentação"
        es: "Es un producto o elemento del segmento de tráfico y pavimentación"
        en: "It is a product or element of the traffic and paving segment"
      Códigos:
        código.abnt: "[ 3E.08 ]"

    - Classe: Produto.de.Fundação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de estrutura de fundação"
        es: "Es un producto o elemento del segmento de estructura de la cimentación"
        en: "It is a product or element of the foundation structure segment"
      Códigos:
        código.abnt: "[ 3E.10 ]"

    - Classe: Produto.de.Estrutura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de estrutura"
        es: "Es un producto o elemento del segmento de estructura"
        en: "It is a product or element of the structure segment"
      Códigos:
        código.abnt: "[ 3E.12 ]"

    - Classe: Produto.de.Vedação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de vedação, paredes e telhados"
        es: "Es un producto o elemento del segmento de sellado, paredes y tejados"
        en: "It is a product or element of the sealing, walls and roofs segment"
      Códigos:
        código.abnt: "[ 3E.14 ]"

    - Classe: Produto.de.Acabado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de acabado"
        es: "Es un producto o elemento del segmento terminado"
        en: "It is a product or element of the finished segment"
      Códigos:
        código.abnt: "[ 3E.16 ]"

    - Classe: Produto.de.Abertura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de aberturas e esquadrias"
        es: "Es un producto o elemento del segmento de aberturas y marcos"
        en: "It is a product or element of the openings and frames segment"
      Códigos:
        código.abnt: "[ 3E.20 ]"

    - Classe: Produto.de.Acústica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de acústica"
        es: "Es un producto o elemento del segmento acústico"
        en: "It is a product or element of the acoustics segment"
      Códigos:
        código.abnt: "[ 3E.22 ]"

    - Classe: Produto.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de elétrica"
        es: "Es un producto o elemento del segmento eléctrico"
        en: "It is a product or element of the electrical segment"
      Códigos:
        código.abnt: "[ 3E.26 ]"

    - Classe: Produto.de.Iluminação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de Iluminação"
        es: "Es un producto o elemento del segmento de Iluminación"
        en: "It is a product or element of the Lighting segment"
      Códigos:
        código.abnt: "[ 3E.28 ]"

    - Classe: Produto.de.Exaustão.Ventilação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de exaustão e ventilação"
        es: "Es un producto o elemento del segmento de extracción y ventilación"
        en: "It is a product or element of the exhaust and ventilation segment"
      Códigos:
        código.abnt: "[ 3E.30 ]"

    - Classe: Produto.de.Telecom.Urbana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de rede de telecom urbana"
        es: "Es un producto o elemento del segmento de la red de telecomunicaciones urbana"
        en: "It is a product or element of the urban telecom network segment"
      Códigos:
        código.abnt: "[ 3E.32 ]"

    - Classe: Produto.de.Telecom.Predial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de rede de telecom predial"
        es: "Es un producto o elemento del segmento de redes de telecomunicaciones en construcción"
        en: "It is a product or element of the building telecom network segment"
      Códigos:
        código.abnt: "[ 3E.34 ]"

    - Classe: Produto.de.Hidráulica.Urbana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de rede de hidráulica urbana"
        es: "Es un producto o elemento del segmento de la red de hidráulica urbana"
        en: "It is a product or element of the urban hydraulics network segment"
      Códigos:
        código.abnt: "[ 3E.36 ]"

    - Classe: Produto.de.Hidráulica.Predial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de rede hidráulica predial"
        es: "Es un producto o elemento del segmento de redes hidráulicas para edificios"
        en: "It is a product or element of the building hydraulic network segment"
      Códigos:
        código.abnt: "[ 3E.38 ]"

    - Classe: Produto.de.Pluvial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de rede pluvial"
        es: "Es un producto o elemento del segmento de la red de aguas pluviales"
        en: "It is a product or element of the rainwater network segment"
      Códigos:
        código.abnt: "[ 3E.40 ]"

    - Classe: Produto.de.Esgoto.Predial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de rede de esgoto predial"
        es: "Es un producto o elemento del segmento de la red de alcantarillado del edificio"
        en: "It is a product or element of the building sewer network segment"
      Códigos:
        código.abnt: "[ 3E.42 ]"

    - Classe: Produto.de.Esgoto.Urbano
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de rede de esgoto urbano"
        es: "Es un producto o elemento del segmento de la red de alcantarillado urbano"
        en: "It is a product or element of the urban sewer network segment"
      Códigos:
        código.abnt: "[ 3E.44 ]"

    - Classe: Produto.de.Resíduo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de tratamento de resíduos"
        es: "Es un producto o elemento del segmento de tratamiento de residuos"
        en: "It is a product or element of the waste treatment segment"
      Códigos:
        código.abnt: "[ 3E.48 ]"

    - Classe: Produto.de.Refrigeração
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de refrigeração"
        es: "Es un producto o elemento del segmento de refrigeración"
        en: "It is a product or element of the refrigeration segment"
      Códigos:
        código.abnt: "[ 3E.50 ]"

    - Classe: Produto.de.Aquecimento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de aquecimento"
        es: "Es un producto o elemento del segmento de calentamiento"
        en: "It is a product or element of the heating segment"
      Códigos:
        código.abnt: "[ 3E.52 ]"

    - Classe: Produto.de.Gases
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de gases"
        es: "Es un producto o elemento del segmento de gas"
        en: "It is a product or element of the gas segment"
      Códigos:
        código.abnt: "[ 3E.54 ]"

    - Classe: Produto.de.Mobiliário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de mobiliário"
        es: "Es un producto o elemento del segmento del mobiliario"
        en: "It is a product or element of the furniture segment"
      Códigos:
        código.abnt: "[ 3E.56 ]"

    - Classe: Produto.de.Automação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de automação"
        es: "Es un producto o elemento del segmento de automatización"
        en: "It is a product or element of the automation segment"
      Códigos:
        código.abnt: "[ 3E.58 ]"

    - Classe: Produto.de.Proteção.de.Descargas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de proteção de descargas atmosfêricas"
        es: "Es un producto o elemento del segmento de protección contra rayos"
        en: "It is a product or element of the lightning protection segment"
      Códigos:
        código.abnt: "[ 3E.60 ]"

    - Classe: Produto.de.Proteção.de.Incêndio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de proteção de incêndio"
        es: "Es un producto o elemento del segmento de protección contra incendios"
        en: "It is a product or element of the fire protection segment"
      Códigos:
        código.abnt: "[ 3E.62 ]"

    - Classe: Produto.de.Segurança.Patrimonial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Fornecidos
        Niv3: Segmentos.dos.Produto
        Niv4: Segmento.do.Produto
      Definição:
        pt: "É um produto ou elemento do segmento de segurança patrimonial"
        es: "Es un producto o elemento del segmento de seguridad de propiedades"
        en: "It is a product or element of the property security segment"
      Códigos:
        código.abnt: "[ 3E.64 ]"

    - Classe: Produto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Compras
        Niv3: Compras.Materiais
        Niv4: Produtos
      Definição:
        pt: "É um produto especificado para o projeto."
        es: "Es un producto especificado para el proyecto."
        en: "It is a product specified for the project."
      Códigos:
        código.abnt: "[ 3E.64 ]"

    - Classe: Produtor
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Compras
        Niv3: Compras.Materiais
        Niv4: Produtores
      Definição:
        pt: "É um produtor, vendedor ou fornecedos que atuou para o projeto."
        es: "Es un productor, vendedor o proveedor que actuó para el proyecto."
        en: "It is a producer, seller or supplier who acted for the project."
      Códigos:
        código.abnt: "[ 3E.64 ]"

  Individuos:
    - Indivíduo:
        nome: BR_NACIONAL
        classe: De.Especificação.BR
        Fatos:
          descrição: "Conteiner principal da Especificação mínima de requisitos BIM para projetos da administração publica (Em desenvolvimento)."

    - Indivíduo:
        nome: Prj.Projeto.01
        classe: Projeto
        Fatos:
          descrição: "Especificaçõs do projeto Prj.Nome.01."

    - Indivíduo:
        nome: Prj.Catálogo
        classe: De.Compras
        Fatos:
          é.pertencente.a: "Prj.Projeto.01"
          descrição: "Especificação do Catálogo de Fabricante de produtos usados no projeto Prj.Nome.01."

    - Indivíduo:
        nome: Peças.Sanitárias
        classe: Compras.Materiais
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Especificação do Catálogo de Fabricante de peças sanitárias usadas no projeto."

    - Indivíduo:
        nome: Peças.Estruturais
        classe: Compras.Materiais
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Especificação do Catálogo de Fabricante de peças estruturais usadas no projeto."

    - Indivíduo:
        nome: Peças.Mobiliário
        classe: Compras.Materiais
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Especificação do Catálogo de Fabricante de mobiliários usados no projeto."

    - Indivíduo:
        nome: Peças.Hidráulicas
        classe: Compras.Materiais
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Especificação do Catálogo de Fabricante de peças hidráulicas usadas no projeto."

    - Indivíduo:
        nome: Equipamentos.Saúde
        classe: Compras.Materiais
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Especificação do Catálogo de Fabricante de equipamentos hospitalares usados no projeto."

    - Indivíduo:
        nome: AtenuaSom
        classe: Acu.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de soluções acústicas para o projeto."
          endereço.website: "https://www.atenuasom.com.br"
          fabricante.de: "Esquadrias acústicas: janelas antirruído, portas antirruído, portas e janelas minimalistas de grandes dimensões."

    - Indivíduo:
        nome: Knauf
        classe: Arq.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de produtos de construção a seco."
          endereço.website: "https://www.knauf.com"
          fabricante.de: "Soluções de construção a seco: drywall, tetos, forros e fachadas."

    - Indivíduo:
        nome: SG.Quartzolit
        classe: Arq.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de argamassas industrializadas."
          endereço.website: "https://www.quartzolit.weber"
          fabricante.de: "Argamassas, rejuntes, impermeabilizantes, limpadores, adesivos, selantes, pisos, lixa e tintas."

    - Indivíduo:
        nome: Gerdau
        classe: Est.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de perfis laminados estruturais."
          endereço.website: "https://mais.gerdau.com.br"
          fabricante.de: "Peças estruturais de aço: perfis laminados W, HP, I, cantoneiras, barras, arames, pregos, chapas, estribos, guias de elevadores, malhas."

    - Indivíduo:
        nome: Cassol
        classe: Est.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de soluções para a construção pré-Fabricada."
          endereço.website: "https://www.cassol.ind.br"
          fabricante.de: "Elementos de concreto pre-fabricado: colunas, vigas, lajes alveolares."

    - Indivíduo:
        nome: Fischer
        classe: Ger.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de produtos de fixação."
          endereço.website: "https://www.fischerbrasil.com.br"
          fabricante.de: "Elementos de fixação: parafusos, chumbadores e fixação para diversos itens da construção."

    - Indivíduo:
        nome: Protec
        classe: Hos.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de equipamentos hospitalares."
          endereço.website: "https://www.protec.com.br"
          fabricante.de: "Equipamentos hospitalares: oxímetros, analisadores, monitores multiparamétricos, ventiladores pulmonares, etc."

    - Indivíduo:
        nome: SG.Canalização
        classe: Ins.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de produtos de saneamento básico."
          endereço.website: "https://www.sgpam.com.br"
          fabricante.de: "Peças para saneamento básico em ferro fundido dúctil: tubos, conexões, válvulas e acessórios."

    - Indivíduo:
        nome: Tubrax
        classe: Ins.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de equipamentos sanitários, marca da empresa Grupo TBX."
          endereço.website: "https://www.tubrax.com.br"
          fabricante.de: "Equipamentos sanitários e cozinhas: bacias monobloco e convencionais, cubas de aço inox e cerâmica, banheiras, canal organizador, tanques, acessórios."

    - Indivíduo:
        nome: Valeflux
        classe: Ins.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de produtos para tubulações sanitárias e industriais."
          endereço.website: "https://valeflux.com.br"
          fabricante.de: "Peças de aço para tubulações sanitárias e industriais: tubos, conexões, válvulas e acessórios."

    - Indivíduo:
        nome: Sanitrit
        classe: Ins.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de soluções de esgotamento sanitário."
          endereço.website: "https://www.sfasanitrit.com.br"
          fabricante.de: "Bacias inteligentes, bombas, drenos e trituradores sanitários."

    - Indivíduo:
        nome: Deca
        classe: Ins.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de equipamentos sanitários para banho e cozinha."
          endereço.website: "https://www.deca.com.br"
          fabricante.de: "Equipamentos sanitários de banheiro e cozinha: bacias, cubas, lavatórios, bidês, chuveiros, duchas, torneiras, misturadores, válvulas, acessórios."

    - Indivíduo:
        nome: Celite
        classe: Ins.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de equipamentos sanitários para banho e cozinha."
          endereço.website: "https://www.celite.com.br"
          fabricante.de: "Equipamentos sanitários de banheiro e cozinha: bacias, cubas, lavatórios, bidês, chuveiros, duchas, torneiras, misturadores, válvulas, acessórios."

    - Indivíduo:
        nome: Tigre
        classe: Ins.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de produtos de instalações sanitárias."
          endereço.website: "https://www.tigre.com.br"
          fabricante.de: "Tubulações predias em PVC: tubos de alimentação e esgoto, conexões, ralos e acessórios para hidráulica predial."
          fornecedor.de: "Tubos de alimentação e esgoto em PVC, conexões, ralos e acessórios para hidráulica predial."

    - Indivíduo:
        nome: Lumini
        classe: Ilu.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de sistemas de iluminação com design."
          endereço.website: "https://www.lumini.com.br"
          fabricante.de: "Sistemas de iluminação."
          fornecedor.de: "Lâmpadas de leds, luminárias exteriores e interiores, luminárias pendentes e embutidas, arandelas, balizadores, postes, projetores."

    - Indivíduo:
        nome: Philips
        classe: Ilu.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de sistemas de iluminação convencional, industrial e varejo."
          endereço.website: "https://www.lighting.philips.com.br"
          fabricante.de: "Sistemas de iluminação."
          fornecedor.de: "Lâmpadas e fitas de leds, luminárias exteriores e interiores, luminárias pendentes e embutidas, arandelas, balizadores, postes, projetores, drivers."

    - Indivíduo:
        nome: SXL
        classe: Ilu.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de sistemas de iluminação."
          endereço.website: "https://sxlighting.com"
          fabricante.de: "Sistemas de iluminação."
          fornecedor.de: "Lâmpadas de leds, luminárias exteriores e interiores, luminárias pendentes e embutidas, arandelas, balizadores, postes, projetores."

    - Indivíduo:
        nome: Otis
        classe: Mec.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de equipamento de transporte vertical."
          endereço.website: "https://www.otis.com.br"
          fabricante.de: "Sistemas de transporte vertical."
          fornecedor.de: "Elevadores de passageiros e de cargas, escadas rolantes e esteiras rolantes."

    - Indivíduo:
        nome: Tke
        classe: Mec.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de equipamento de transporte vertical."
          endereço.website: "https://www.tkelevator.com"
          fabricante.de: "Sistemas de transporte vertical."
          fornecedor.de: "Elevadores de passageiros e de cargas, escadas rolantes e esteiras rolantes."

    - Indivíduo:
        nome: Atlas
        classe: Mec.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de equipamento de transporte vertical."
          endereço.website: "https://www.schindler.com.br"
          fabricante.de: "Sistemas de transporte vertical."
          fornecedor.de: "Elevadores de passageiros e de cargas, escadas rolantes e esteiras rolantes."

    - Indivíduo:
        nome: Tecnoflex
        classe: Mob.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de mobiliário para escritórios."
          endereço.website: "https://tecnoflex.com"
          fabricante.de: "Sistemas de mobiliário corporativo."
          fornecedor.de: "Mesas, mesas elevatórias, cadeiras, sofás modulares, paineis privativos, cabines acústicas, divisórias, nichos, sistemas de arquivos, armários, divisores."

    - Indivíduo:
        nome: Exponencial.Móveis
        classe: Mob.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de mobiliário para escritórios."
          endereço.website: "https://www.exponencial.com.br"
          fabricante.de: "Moveis de aço para a indústria."
          fornecedor.de: "Prateleiras, bancadas, mesas de separação, armários para ferramentas, arquivos e ficharios de aço, balções, roupeiros, carrinhos de transporte."

    - Indivíduo:
        nome: Alberflex
        classe: Mob.Fabricante
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Fabricante de mobiliário para escritórios."
          endereço.website: "https://www.alberflex.com.br"
          fabricante.de: "Sistemas de mobiliário corporativo."
          fornecedor.de: "Mesas, estações plataforma, cadeiras, suportes, paineis, divisórias, nichos, sistemas de arquivos, armários, divisores."

    - Indivíduo:
        nome: Sodimac
        classe: Ger.Vendedor
        Fatos:
          é.pertencente.a: "Prj.Catálogo"
          descrição: "Loja de materiais de construção."
          endereço.website: "https://www.sodimac.com.br"

---
