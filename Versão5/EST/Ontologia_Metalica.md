---
type: Metalica
título: Arquivo de consulta do tema Metalica
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 14/12/2026 12:07:53
---
```yaml

Ontologia:
  Informação:
          DataHora: "14/12/2026 11:58:41"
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

    - Classe: Cola.Espuma
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Adesivos
      Definição:
        pt: "Material construtivo usado para aderir espumas."
        es: "Material de construcción utilizado para adherir espumas."
        en: "Construction material used to adhere foams."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_FloorsSubstrate : OST_WallsSubstrate : OST_CeilingsSubstrate ]"
        classe.ifc: "[ IfcMaterial : IfcFastener ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Cola.Louça
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Adesivos
      Definição:
        pt: "Material construtivo usado para aderir louças."
        es: "Material de construcción utilizado para adherir la vajilla."
        en: "Construction material used to adhere crockery."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_FloorsSubstrate : OST_WallsSubstrate : OST_CeilingsSubstrate ]"
        classe.ifc: "[ IfcMaterial : IfcFastener ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Cola.Madeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Adesivos
      Definição:
        pt: "Material construtivo usado para aderir madeiras."
        es: "Material de construcción utilizado para adherir madera."
        en: "Construction material used to adhere wood."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_FloorsSubstrate : OST_WallsSubstrate : OST_CeilingsSubstrate ]"
        classe.ifc: "[ IfcMaterial : IfcFastener ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Cola.Metal
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Adesivos
      Definição:
        pt: "Material construtivo usado para aderir metais."
        es: "Material de construcción utilizado para adherir metales."
        en: "Construction material used to adhere metals."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_FloorsSubstrate : OST_WallsSubstrate : OST_CeilingsSubstrate ]"
        classe.ifc: "[ IfcMaterial : IfcFastener ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Cola.Textil
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Adesivos
      Definição:
        pt: "Material construtivo usado para aderir texteis."
        es: "Material de construcción utilizado para unir textiles."
        en: "Construction material used to bond textiles."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_FloorsSubstrate : OST_WallsSubstrate : OST_CeilingsSubstrate ]"
        classe.ifc: "[ IfcMaterial : IfcFastener ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Defloculante
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Aditivos
      Definição:
        pt: "Usado para melhorar a trabalhabilidade do material."
        es: "Se usa para mejorar la manifiabilidad del material."
        en: "Used to improve the workability of the material."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Pigmento
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Aditivos
      Definição:
        pt: "Usado para alterar as propriedades cromáticas."
        es: "Se usaba para cambiar propiedades cromáticas."
        en: "Used to change chromatic properties."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_MaterialTags ]"
        classe.ifc: "[ IfcMaterial : IfcText : IfcLabel : IfcMaterialRelationship ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Argamassa.Baritada
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Argamassas
      Definição:
        pt: "Material construtivo usado para proteger da emissão de radiação em salas radiológicas de ambientes hospitalares (salas de radioterapia, radiologia, medicina nuclear de centros de saúde)."
        es: "Material de construcción utilizado para proteger contra la emisión de radiación en salas radiológicas en entornos hospitalarios (radioterapia, radiología, salas de medicina nuclear de centros de salud)."
        en: "Construction material used to protect from radiation emission in radiological rooms in hospital environments (radiotherapy, radiology, nuclear medicine rooms of health centers)."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_WallsSubstrate : OST_FloorsSubstrate : OST_WallsInsulation : OST_FloorsInsulation ]"
        classe.ifc: "[ IfcMaterial : IfcCoveringINSULATION ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Argamassa.Colante
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Argamassas
      Definição:
        pt: "Material construtivo usado para colar peças cerámicas ou porcelanatos em paredes ou pisos."
        es: "Material de construcción utilizado para pegar azulejos cerámicos o de porcelana a paredes o suelos."
        en: "Construction material used to glue ceramic or porcelain tiles to walls or floors."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_WallsSubstrate : OST_FloorsSubstrate : OST_WallsInsulation : OST_FloorsInsulation ]"
        classe.ifc: "[ IfcMaterial : IfcCoveringMEMBRANE ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Argamassa.Isolante
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Argamassas
      Definição:
        pt: "Material construtivo usado para as camadas com isolamento polimérico."
        es: "Material de construcción utilizado para las capas con aislamiento polimérico."
        en: "Construction material used for the layers with polymeric insulation."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_WallsSubstrate : OST_FloorsSubstrate : OST_WallsInsulation : OST_FloorsInsulation ]"
        classe.ifc: "[ IfcMaterial : IfcCoveringINSULATION ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Argamassa.Lastro
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Argamassas
      Definição:
        pt: "Material construtivo usado para a formação de contrapisos ou camadas de lastro em pisos ou nas vias de tránsito e tráfego."
        es: "Material de construcción utilizado para la formación de subsuelos o capas de lastre en suelos o en tráfico y rutas de tráfico."
        en: "Construction material used for the formation of subfloors or ballast layers on floors or on traffic and traffic routes."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_WallsSubstrate : OST_FloorsSubstrate : OST_WallsInsulation : OST_FloorsInsulation ]"
        classe.ifc: "[ IfcMaterial : IfcCoveringMEMBRANE ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Argamassa.Reguladora
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Argamassas
      Definição:
        pt: "Material construtivo usado para regularizar e acabar as alvenarias. Incluem os chapiscos, emboços e rebocos."
        es: "Material de construcción utilizado para regularizar y acabar la mampostería. Incluyen fundiciones en bruto, yesos y yesos."
        en: "Construction material used to regularize and finish the masonry. They include roughcasts, plasters and plasters."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_WallsSubstrate : OST_FloorsSubstrate : OST_WallsInsulation : OST_FloorsInsulation ]"
        classe.ifc: "[ IfcMaterial : IfcCoveringINSULATION ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C10
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Reguladores
      Definição:
        pt: "Material construtivo usado como concreto magro para lastro de regularização não estrutural."
        es: "Material de construcción utilizado como hormigón pobre para lastre de regularización no estructural."
        en: "Construction material used as lean concrete for non-structural regularization ballast."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_WallsSubstrate : OST_FloorsSubstrate : OST_WallsInsulation : OST_FloorsInsulation ]"
        classe.ifc: "[ IfcMaterial : IfcCoveringMEMBRANE ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C15
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Reguladores
      Definição:
        pt: "Material construtivo usado como concreto de contrapiso, enchimento, calçadas não permitido em armado estrutural."
        es: "Material de construcción utilizado como hormigón de contrapiso, relleno y aceras sin resistencia para refuerzo estructural."
        en: "Construction material used as subfloor concrete, filling, sidewalks not allowed in structural reinforcement."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Parts : OST_WallsSubstrate : OST_FloorsSubstrate : OST_WallsInsulation : OST_FloorsInsulation ]"
        classe.ifc: "[ IfcMaterial : IfcCoveringMEMBRANE ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C20
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Estruturais
      Definição:
        pt: "Material construtivo usado como concreto mínimo para concreto armado em ambientes pouco agressivos."
        es: "Material de construcción utilizado como hormigón armado mínimo en entornos de baja agresividad."
        en: "Construction material used as minimum concrete for reinforced concrete in low aggressive environments."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C25
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Estruturais
      Definição:
        pt: "Material construtivo usado como concreto estrutural em obras correntes: sapatas, vigas, pilares, lajes"
        es: "Material de construcción utilizado como hormigón estructural en obras de: zapatas, vigas, columnas, losas."
        en: "Construction material used as structural concrete in current works: footings, beams, columns, slabs"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C30
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Estruturais
      Definição:
        pt: "Material construtivo usado como concreto de ambientes urbanos agressivos, pisos industriais, cargas elevadas."
        es: "Material de construcción utilizado como hormigón para entornos urbanos agresivos, suelos industriales, cargas elevadas."
        en: "Construction material used as concrete for aggressive urban environments, industrial floors, high loads."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C35
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Estruturais
      Definição:
        pt: "Material construtivo usado como concreto de estruturas solicitadas, pré-moldados, elementos esbeltos."
        es: "Material de construcción utilizado como hormigón para estructuras solicitadas, elementos prefabricados, delgados."
        en: "Construction material used as concrete for requested structures, precast, slender elements."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C40
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Estruturais
      Definição:
        pt: "Material construtivo usado como concreto de ambientes marinhos/industriais agressivos, edifícios altos."
        es: "Material de construcción utilizado como hormigón para entornos marinos/industriales hostiles, edificios altos."
        en: "Construction material used as concrete for harsh marine/industrial environments, tall buildings."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C45
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Estruturais
      Definição:
        pt: "Material construtivo usado como concreto de protendidos e pré-moldados de maior desempenho."
        es: "Material de construcción utilizado como hormigón pretenado y prefabricado con mayor rendimiento."
        en: "Construction material used as prestressed and precast concrete with higher performance."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C50
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Estruturais
      Definição:
        pt: "Material construtivo usado como concreto de protendidos e obras especiais."
        es: "Material de construcción utilizado como hormigón pretensado y obras especiales."
        en: "Construction material used as prestressed concrete and special works."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C55
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Estruturais
      Definição:
        pt: "Material construtivo usado como concreto de concretos de alto desempenho (pontes, túneis e Obras de Arte Especial OAE)."
        es: "Material de construcción utilizado como hormigón para hormigones de alto rendimiento (puentes, túneles y obras especiales de arte de la OAE)."
        en: "Construction material used as concrete for high-performance concretes (bridges, tunnels and OAE Special Works of Art)."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Concreto.C100
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Estruturais
      Definição:
        pt: "Material construtivo usado como concreto de concretos de alto desempenho (pontes, túneis e Obras de Arte Especial OAE)."
        es: "Material de construcción utilizado como hormigón para hormigones de alto rendimiento (puentes, túneles y obras especiales de arte de la OAE)."
        en: "Construction material used as concrete for high-performance concretes (bridges, tunnels and OAE Special Works of Art)."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Tubo.de.Concreto.Armado
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Formados
      Definição:
        pt: "Material construtivo usado para conduzir água de drenagem pluvial, sob vias públicas e grandes aterros"
        es: "Material de construcción utilizado para conducir el drenaje de aguas pluviales bajo carreteras públicas y grandes terraplenes"
        en: "Construction material used to conduct rainwater drainage, under public roads and large embankments"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentCULVERT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.Concreto.Simples
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Formados
      Definição:
        pt: "Material construtivo usado para conduzir água de drenagem pluvial superficial e galerias leves."
        es: "Material de construcción utilizado para realizar el drenaje superficial de aguas pluviales y las galerías de iluminación."
        en: "Construction material used to conduct surface rainwater drainage and light galleries."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentCULVERT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.Concreto.Perfurado
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Formados
      Definição:
        pt: "Material construtivo usado para conduzir água de drenagem, com aberturas ao longo da peça."
        es: "Material de construcción utilizado para conducir el agua de drenaje, con aberturas a lo largo de la pieza."
        en: "Construction material used to conduct drainage water, with openings along the piece."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentCULVERT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.Concreto.Cravação
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Concretos.Formados
      Definição:
        pt: "Material construtivo usado para instalação subterrânea por método não destrutivo."
        es: "Material de construcción utilizado para la instalación subterránea mediante métodos no destructivos."
        en: "Construction material used for underground installation by non-destructive method."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentCULVERT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Espuma.Expandida
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Espumados
      Definição:
        pt: "Material construtivo usado para tampar as frestas ou cobrir em tubulações pré-isoladas e impedir a troca de calor."
        es: "Material de construcción utilizado para tapar huecos o cubrir tuberías preaisladas y evitar el intercambio de calor."
        en: "Construction material used to plug gaps or cover in pre-insulated pipes and prevent heat exchange."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Espuma.MPU
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Espumados
      Definição:
        pt: "Material construtivo usado para fazer placas rígidas pré-fabricadas e montadas para formar os dutos de AVAC. Substituem o duto metálico tradicional, agregando isolamento térmico no próprio painel e reduzindo o peso estrutural."
        es: "Material de construcción utilizado para fabricar placas rígidas prefabricadas y ensambladas para formar conductos HVAC. Sustituyen al conducto metálico tradicional, añadiendo aislamiento térmico al propio panel y reduciendo el peso estructural."
        en: "Construction material used to make prefabricated and assembled rigid plates to form HVAC ducts. They replace the traditional metal duct, adding thermal insulation to the panel itself and reducing structural weight."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Espuma.PIR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Espumados
      Definição:
        pt: "Material construtivo usado para fazer placas rígidas por poliisocianurato revestidas por lâminas de alumínio em ambas as faces. Para fechamentos como paredes e coberturas."
        es: "Material de construcción utilizado para fabricar placas rígidas de poliisocianurato recubiertas con láminas de aluminio en ambos lados. Para recintos como paredes y tejados."
        en: "Construction material used to make rigid polyisocyanurate plates coated with aluminum sheets on both sides. For enclosures such as walls and roofs."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Espuma.PUR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Espumados
      Definição:
        pt: "Material construtivo usado para fazer placas rígidas por poliuretano revestidas por lâminas de alumínio em ambas as faces. Para fechamentos como paredes e coberturas."
        es: "Material de construcción utilizado para fabricar placas rígidas de poliuretano recubiertas con láminas de aluminio en ambos lados. Para cierres como paredes y tejados."
        en: "Construction material used to make rigid polyurethane plates coated with aluminum sheets on both sides. For closures such as walls and roofs."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Lã.de.Rocha 
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Isolantes
      Definição:
        pt: "Material construtivo usado para fazer mantas rígidas ou flexíveis aplicadas ao redor de dutos metálicos ou tubulações de grande porte para isolamento térmico e acústico, resistência ao fogo."
        es: "Material de construcción utilizado para fabricar mantas rígidas o flexibles que se aplican alrededor de conductos metálicos o tuberías grandes para aislamiento térmico y acústico, resistencia al fuego."
        en: "Construction material used to make rigid or flexible blankets applied around metal ducts or large pipes for thermal and acoustic insulation, fire resistance."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Lã.de.Vidro 
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Isolantes
      Definição:
        pt: "Material construtivo usado para cobrir serpentinas de alumínio com lã de vidro e filme plástico externo. Utilizadas nas conexões finais entre os dutos rígidos e os difusores de ar."
        es: "Material de construcción utilizado para cubrir bobinas de aluminio con lana de vidrio y película plástica externa. Utilizado en las conexiones finales entre conductos rígidos y difusores de aire."
        en: "Construction material used to cover aluminum coils with glass wool and external plastic film. Used in the final connections between rigid ducts and air diffusers."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Borracha.Antivibratória
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Isolantes
      Definição:
        pt: "Material construtivo usado para absorver vibrações dos compressores e ventiladores. Colocado em cantoneiras, tirantes e suportes de fixação impedindo a transmissão de ruído para a estrutura do edifício."
        es: "Material de construcción utilizado para absorber las vibraciones de compresores y ventiladores. Se colocan en ángulos, barras de dirección y soportes de fijación para evitar la transmisión de ruido a la estructura del edificio."
        en: "Construction material used to absorb vibrations from compressors and fans. Placed on angles, tie rods and fixing brackets preventing the transmission of noise to the building structure."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Borracha.Elastomérica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Isolantes
      Definição:
        pt: "Material construtivo usado para isolar tubulações de refrigerante e água gelada. Material de estrutura celular fechada flexível. Evita a condensação superficial e a perda de eficiência."
        es: "Material de construcción utilizado para aislar tuberías de refrigerante y agua fría. Material flexible de estructura de celda cerrada. Evita la condensación superficial y la pérdida de eficiencia."
        en: "Construction material used to insulate refrigerant and chilled water pipes. Flexible closed cell structure material. Avoids surface condensation and loss of efficiency."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Aço.Estrutural
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Ligas.Estruturais
      Definição:
        pt: "Material construtivo usado para a estrutura são ligas de aços estruturais."
        es: "Material de construcción utilizado para la estructura. Son aleaciones de aceros estructurales."
        en: "Construction material used for the structure are structural steel alloys."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember : IfcElementAssembly : IfcMechanicalFastener ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Alumínio.Estrutural
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Ligas.Estruturais
      Definição:
        pt: "Material construtivo usado para a estrutura são ligas de alumínios estruturais."
        es: "Material de construcción utilizado para la estructura. Son aleaciones de aluminios estructurales."
        en: "Construction material used for the structure are structural aluminum alloys."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_Rebar : OST_AreaRein : OST_StructuralFoundation : OST_StructuralColumns : OST_StructuralFraming : OST_StructuralTendons : OST_StructuralStiffener : OST_StructuralTruss : OST_StructConnectionAnchors : OST_StructConnectionBolts : OST_StructConnectionPlates : OST_StructConnectionShearStuds : OST_HorizontalBracing : OST_VerticalBracing : OST_KickerBracing ]"
        classe.ifc: "[ IfcMaterial : IfcReinforcingBar : IfcStructuralSurfaceMember : IfcFooting : IfcColumn : IfcBeam : IfcMember : IfcElementAssembly : IfcMechanicalFastener ]"
      Códigos:
        código.abnt: "[ 0M ]"

    - Classe: Caixa.Metálica.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Caixas.Metálicas
      Definição:
        pt: "Material construtivo usado para terminais metálicos ou caixas metálicas de distribuição de elétrica."
        es: "Material de construcción utilizado para terminales metálicos o cajas metálicas de distribución eléctrica."
        en: "Construction material used for metal terminals or metal electrical distribution boxes."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Caixa.Metálica.de.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Caixas.Metálicas
      Definição:
        pt: "Material construtivo usado para terminais metálicos ou caixas metálicas de distribuição de redes de dados e telecomunicações."
        es: "Material de construcción utilizado para terminales metálicos o cajas metálicas para la distribución de redes de datos y telecomunicaciones."
        en: "Construction material used for metal terminals or metal boxes for distribution of data and telecommunications networks."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Caixa.PVC.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Caixas.Plásticas
      Definição:
        pt: "Material construtivo usado para terminais plásticos ou caixas de plásticos de distribuição de elétrica."
        es: "Material de construcción utilizado para terminales de plástico o cajas de distribución eléctrica de plástico."
        en: "Construction material used for plastic terminals or plastic electrical distribution boxes."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Caixa.PVC.de.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Caixas.Plásticas
      Definição:
        pt: "Material construtivo usado para terminais plásticos ou caixas de plásticos de distribuição de redes de dados e telecomunicações."
        es: "Material de construcción utilizado para terminales o cajas de plástico para la distribución de redes de datos y telecomunicaciones."
        en: "Construction material used for plastic terminals or plastic boxes for distribution of data and telecommunications networks."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Calha.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Calhas.Metálicas
      Definição:
        pt: "Material construtivo usado para conduzir a fiação dentro de calhas de calhas de elétrica."
        es: "Material de construcción utilizado para conducir el cableado dentro de canalones eléctricos."
        en: "Construction material used to conduct wiring inside electrical gutters."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Calha.de.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Calhas.Metálicas
      Definição:
        pt: "Material construtivo usado para conduzir a fiação dentro de calhas de rede de dados e telecomunicações."
        es: "Material de construcción utilizado para realizar cableado dentro de las vías de la red de datos y telecomunicaciones."
        en: "Construction material used to conduct wiring within data and telecommunications network rails."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Calha.de.Pluvial
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Calhas.Metálicas
      Definição:
        pt: "Material construtivo usado para coletar de água de telhados."
        es: "Material de construcción para colectar agua pluvial en tejados."
        en: "-2146826242"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork : OST_Roofs ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting : IfcRoof]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Calha.Leito.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Calhas.Metálicas
      Definição:
        pt: "Material construtivo usado para conduzir a fiação de elétrica."
        es: "Material de construcción utilizado para conducir el cableado eléctrico."
        en: "Construction material used to conduct electrical wiring."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Calha.Leito.de.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Calhas.Metálicas
      Definição:
        pt: "Material construtivo usado para conduzir a fiação das redes de dados e telecomunicações."
        es: "Material de construcción utilizado para realizar el cableado de redes de datos y telecomunicaciones."
        en: "Construction material used to conduct the wiring of data and telecommunications networks."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Canaleta.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Calhas.Plásticas
      Definição:
        pt: "Material construtivo usado para conduzir canaletas de elétrica."
        es: "Material de construcción utilizado para accionar canales eléctricos."
        en: "Construction material used to drive electric channels."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Canaleta.de.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Calhas.Plásticas
      Definição:
        pt: "Material construtivo usado para conduzir canaletas de rede de dados e telecomunicações."
        es: "Material de construcción utilizado para realizar canales de datos y redes de telecomunicaciones."
        en: "Construction material used to conduct data and telecommunications network channels."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Canaleta.de.Pluvial
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Calhas.Plásticas
      Definição:
        pt: "Material construtivo usado para coletar de água de telhados."
        es: "Material de construcción para colectar agua pluvial en tejados."
        en: "-2146826242"
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork : OST_Roofs ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting : IfcRoof]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Conduíte.Flex.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Conduítes.Flex
      Definição:
        pt: "Material construtivo usado para conduzir a fiação elétrica em eletrodutos flexíveis."
        es: "Material de construcción utilizado para conducir el cableado eléctrico en conductos flexibles."
        en: "Construction material used to conduct electrical wiring in flexible conduits."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentFLEXIBLESEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Conduíte.Flex.de.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Conduítes.Flex
      Definição:
        pt: "Material construtivo usado para conduzir a fiação da rede de dados e telecomunicações em condutos flexíveis."
        es: "Material de construcción utilizado para conducir el cableado de la red de datos y telecomunicaciones en conductos flexibles."
        en: "Construction material used to conduct the wiring of the data and telecommunications network in flexible conduits."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentFLEXIBLESEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Conduíte.Rígido.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Conduítes.Rígidos
      Definição:
        pt: "Material construtivo usado para conduzir a fiação elétrica em eletrodutos rígidos."
        es: "Material de construcción utilizado para conducir el cableado eléctrico en conductos rígidos."
        en: "Construction material used to conduct electrical wiring in rigid conduits."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Conduíte.Rígido.de.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Conduítes.Rígidos
      Definição:
        pt: "Material construtivo usado para conduzir a fiação de rede de dados e telecomunicações em condutos rígidos."
        es: "Material de construcción utilizado para realizar el cableado de redes de datos y telecomunicaciones en conductos rígidos."
        en: "Construction material used to conduct data and telecommunications network wiring in rigid conduits."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Fiação.de.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Fiações.Metálicas
      Definição:
        pt: "Material construtivo usado para a fiação nos cabos de elétrica."
        es: "Material de construcción utilizado para cablear cables eléctricos."
        en: "Construction material used for wiring in electrical cables."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_WireMaterials ]"
        classe.ifc: "[ IfcMaterial ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Fiação.de.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Fiações.Metálicas
      Definição:
        pt: "Material construtivo usado para a fiação nos cabos de rede de dados e telecomunicações."
        es: "Material de construcción utilizado para cablear cables de redes de datos y telecomunicaciones."
        en: "Construction material used for wiring in data network and telecommunications cables."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_WireMaterials ]"
        classe.ifc: "[ IfcMaterial ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Grelha.Alumínio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Peças.Metálicas
      Definição:
        pt: "Material construtivo usado para fazer grelhas."
        es: "Material de construcción utilizado para fabricar rejillas."
        en: "Construction material used to make grilles."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Difusor.Alumínio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Peças.Metálicas
      Definição:
        pt: "Material construtivo usado para fazer difusores de ar."
        es: "Material de construcción utilizado para fabricar difusores de aire."
        en: "Construction material used to make ar diffusers."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Quadro.Metálico.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Quadros.Metálicos
      Definição:
        pt: "Material construtivo usado para quadros de passagem ou distribuição metálicos para elétrica."
        es: "Material de construcción utilizado para pasadizos metálicos a eléctricos o tableros de distribución."
        en: "Construction material used for metallic to electrical passage or distribution boards."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Quadro.Metálico.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Quadros.Metálicos
      Definição:
        pt: "Material construtivo usado para quadros de passagem ou distribuição metálicos para rede de dados e telecomunicações."
        es: "Material de construcción utilizado para pasos metálicos o paneles de distribución para redes de datos y telecomunicaciones."
        en: "Construction material used for metal passage or distribution boards for data and telecommunications network."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Quadro.PVC.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Quadros.Plásticos
      Definição:
        pt: "Material construtivo usado para quadros de passagem ou distribuição em PVC para elétrica."
        es: "Material de construcción utilizado para pasajes de PVC o paneles de distribución para electricidad."
        en: "Construction material used for PVC passage or distribution boards for electrical."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Quadro.PVC.Telecom
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Quadros.Plásticos
      Definição:
        pt: "Material construtivo usado para quadros de passagem ou distribuição em PVC para rede de dados e telecomunicações."
        es: "Material de construcción utilizado para pasaportes de PVC o placas de distribución para redes de datos y telecomunicaciones."
        en: "Construction material used for PVC passage or distribution boards for data and telecommunications network."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20 ]"

    - Classe: Vedante.Mastique
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Vedantes
      Definição:
        pt: "Material construtivo usado para selar e ser flexível, resistente a temperatura e umidade. Aplicados em junção de dutos e passagens de tubulações para evitar vazamentos de ar."
        es: "Material de construcción utilizado para sellar y ser flexible, resistente a la temperatura y la humedad. Se aplica en la unión de conductos y conductos de tubería para evitar fugas de aire."
        en: "Construction material used to seal and be flexible, resistant to temperature and humidity. Applied at the junction of ducts and pipe passages to prevent air leaks."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Vedante.Plástico.ABS
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Vedantes
      Definição:
        pt: "Material construtivo usado para fabricar grelhas, difusores e tomadas de ar externo pela durabilidade e facilidade de acabamento."
        es: "Material de construcción utilizado para fabricar rejillas, difusores y tomas de aire externas debido a su durabilidad y facilidad de acabado."
        en: "Construction material used to manufacture grilles, diffusers and external air intakes due to its durability and ease of finishing."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Vedante.de.Silicone
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Vedantes
      Definição:
        pt: "Material construtivo usado para selar e ser flexível, resistente a temperatura e umidade. Aplicados em junção de dutos e passagens de tubulações para evitar vazamentos de ar."
        es: "Material de construcción utilizado para sellar y ser flexible, resistente a la temperatura y la humedad. Se aplica en la unión de conductos y conductos de tubería para evitar fugas de aire."
        en: "Construction material used to seal and be flexible, resistant to temperature and humidity. Applied at the junction of ducts and pipe passages to prevent air leaks."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.Aço.Carbono
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Metálicos
      Definição:
        pt: "Material construtivo usado para conduzir água gelada e água de condensação em diâmetros maiores, devido ao baixo custo em larga escala e alta resistência mecânica em sistemas de AVAC centralizados e chillers."
        es: "Material de construcción utilizado para conducir agua fría y agua de condensación en diámetros mayores, debido al bajo coste a gran escala y la alta resistencia mecánica en sistemas centralizados de climatización y enfriadores."
        en: "Construction material used to conduct chilled water and condensation water in larger diameters, due to the low large-scale cost and high mechanical strength in centralized HVAC systems and chillers."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.Aço.Costura
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Metálicos
      Definição:
        pt: "Material construtivo usado para canalizações de aço com costura (especificações NBR 5580 ou NBR 5590)."
        es: "Material de construcción utilizado para tuberías de acero soldadas (especificaciones NBR 5580 o NBR 5590)."
        en: "Construction material used for welded steel pipes (NBR 5580 or NBR 5590 specifications)."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20.01.01 ]"

    - Classe: Tubo.de.Aço.Galvanizado
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Metálicos
      Definição:
        pt: "Material construtivo usado para fazer as chapas metálicas para fabricar dutos de distribuição de ar. O revestimento de zinco protege o aço contra ferrugem em ambientes internos padrão."
        es: "Material de construcción utilizado para fabricar las chapas metálicas para fabricar conductos de distribución de aire. El recubrimiento de zinc protege el acero del óxido en ambientes interiores estándar."
        en: "Construction material used to make the metal sheets to manufacture air distribution ducts. The zinc coating protects the steel from rust in standard indoor environments."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.Aço.Inoxidável
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Metálicos
      Definição:
        pt: "Material construtivo usado para as instalações industriais, farmacêuticas ou alimentícias que exigem extrema resistência à corrosão, além de alta higiene e longa durabilidade."
        es: "Material de construcción utilizado en instalaciones industriales, farmacéuticas o alimentarias que requieren una resistencia extrema a la corrosión, así como alta higiene y larga durabilidad."
        en: "Construction material used for industrial, pharmaceutical or food facilities that require extreme resistance to corrosion, as well as high hygiene and long durability."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.Alumínio
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Metálicos
      Definição:
        pt: "Material construtivo usado para proteger os tubos e dutos leves das condições ambientais de maior umidade ou presença de agentes corrosivos (como regiões litorâneas ou laboratórios)."
        es: "Material de construcción utilizado para proteger tuberías y conductos de luz de condiciones ambientales de mayor humedad o de la presencia de agentes corrosivos (como regiones costeras o laboratorios)."
        en: "Construction material used to protect light pipes and ducts from environmental conditions of greater humidity or the presence of corrosive agents (such as coastal regions or laboratories)."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.Cobre
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Metálicos
      Definição:
        pt: "Material construtivo usado para canalizações e redes de água quente ou gás. o cobre também é material de tubulações refrigerantes (linhas de líquido e sucção). Possui excelente condutividade térmica, alta resistência à corrosão interna e boa maleabilidade para dobras e soldagem a prata/foscoper."
        es: "Material de construcción utilizado para fontanería y redes de agua caliente o gas. El cobre también es un material para tuberías refrigerantes (líquidos y tuberías de succión). Tiene una excelente conductividad térmica, alta resistencia a la corrosión interna y buena maleabilidad para doblar y soldar con plata/fósforo."
        en: "Construction material used for plumbing and hot water or gas networks. Copper is also a material for refrigerant pipes (liquid and suction lines). It has excellent thermal conductivity, high resistance to internal corrosion and good malleability for bending and silver/phosphor welding."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20.05 ]"

    - Classe: Tubo.de.FoFo
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Metálicos
      Definição:
        pt: "Material construtivo usado para canalizações de saneamento básico de ferro fundido."
        es: "Material de construcción utilizado para tuberías básicas de hierro fundido."
        en: "Construction material used for cast iron basic sanitation pipes."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20.01.07.03 ]"

    - Classe: Tubo.de.Latão
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Metálicos
      Definição:
        pt: "Material construtivo usado para as redes de água o latão."
        es: "Material de construcción utilizado en redes de agua: latón."
        en: "Construction material used for water networks: brass."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.20.05.01 ]"

    - Classe: Tubo.de.Multicamada
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Multicamadas
      Definição:
        pt: "Material construtivo usado para conduzir água. Tubos compostos por uma camada interna de plástico (PEX), uma camada intermediária de alumínio contínuo (Al) e uma camada externa de plástico protetor. Tubo flexível conectado por crimpagem."
        es: "Material de construcción utilizado para conducir agua. Tubos compuestos por una capa interior de plástico (PEX), una capa intermedia de aluminio continuo (Al) y una capa exterior de plástico protector. Tubo flexible conectado mediante crimping."
        en: "Construction material used to conduct water. Tubes composed of an inner layer of plastic (PEX), an intermediate layer of continuous aluminium (Al) and an outer layer of protective plastic. Flexible tube connected by crimping."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.PVC
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Plásticos
      Definição:
        pt: "Material construtivo usado para conduzir as redes de agua e esgoto doméstica. PVC (Policloreto de Vinila)."
        es: "Material de construcción utilizado para conducir redes domésticas de agua y alcantarillado. PVC (cloruro de polivinilo)."
        en: "Construction material used to conduct domestic water and sewage networks. PVC (Polyvinyl Chloride)."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.16 ]"

    - Classe: Tubo.de.PVCO
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Plásticos
      Definição:
        pt: "Material construtivo usado para conduzir as redes de agua e esgoto doméstica. PVC Orientado (Policloreto de Vinila). Material mais resistente que PVC."
        es: "Material de construcción utilizado para conducir redes de agua y alcantarillado domésticas. PVC orientado (cloruro de polivinilo). Material más resistente que el PVC."
        en: "Construction material used to conduct domestic water and sewage networks. Oriented PVC (Polyvinyl Chloride). Material more resistant than PVC."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.16 ]"

    - Classe: Tubo.de.PEAD
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Termoplásticos
      Definição:
        pt: "Material construtivo usado para conduzir redes de água, gás, saneamento, irrigação. Termofusão PEAD (Polietileno de Alta Densidade) é um polímero termoplástico derivado do petróleo."
        es: "Material de construcción utilizado para conducir agua, gas, saneamiento y redes de riego. La termofusión de HDPE (polietileno de alta densidad) es un polímero termoplástico derivado del petróleo."
        en: "Construction material used to conduct water, gas, sanitation, irrigation networks. HDPE (High Density Polyethylene) thermofusion is a thermoplastic polymer derived from petroleum."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.PEX
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Termoplásticos
      Definição:
        pt: "Material construtivo usado para conduzir água gelada ou quente e em linhas de drenagem de condensado, pois são imunes à corrosão e evitam o incrustamento interno."
        es: "Material de construcción utilizado para conducir agua fría o caliente y en las tuberías de drenaje de condensados, ya que son inmunes a la corrosión y evitan el ensuciamiento interno."
        en: "Construction material used to conduct chilled or hot water and in condensate drainage lines, as they are immune to corrosion and prevent internal fouling."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Tubo.de.PPR
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Construtivos
        Niv4: Tubos.Termoplásticos
      Definição:
        pt: "Material construtivo usado para conduzir água gelada ou quente e em linhas de drenagem de condensado, pois são imunes à corrosão e evitam o incrustamento interno."
        es: "Material de construcción utilizado para conducir agua fría o caliente y en las tuberías de drenaje de condensados, ya que son inmunes a la corrosión y evitan el ensuciamiento interno."
        en: "Construction material used to conduct chilled or hot water and in condensate drainage lines, as they are immune to corrosion and prevent internal fouling."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegmentRIGIDSEGMENT : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 0M.20.60.07.09 ]"

    - Classe: Catálogo.de.Fabricante
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Catalogados
        Niv4: Catálogos.de.Produtos
      Definição:
        pt: "Catálogo de materiais e produtos construtivos usado para explicar os modelos ou produtos produzidos por um fabricante. Normalmente com dados de propriedades técnicas dos produtos."
        es: "Catálogo de construcción utilizado para explicar los modelos o productos fabricados por un fabricante. Normalmente con datos sobre las propiedades técnicas de los productos."
        en: "Catalog of material used to explain the models or products produced by a manufacturer. Usually with data on the technical properties of the products."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 5I ]"

    - Classe: Catálogo.de.Fornecedor
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Catalogados
        Niv4: Catálogos.de.Produtos
      Definição:
        pt: "Catálogo de materiais e produtos construtivos usado para explicar os modelos ou produtos vendidos por um fornecedor. Pode misturar produtos de vários fabricantes e ter finalidade ilustrativa comercial."
        es: "Catálogo de construcción utilizado para explicar los modelos o productos vendidos por un proveedor. Puede mezclar productos de varios fabricantes y tener un propósito ilustrativo comercial."
        en: "Catalog of material used to explain the models or products sold by a supplier. It can mix products from several manufacturers and have a commercial illustrative purpose."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 5I ]"

    - Classe: Catálogo.de.Construtor
      Hierarquia:
        Niv1: Conceitos
        Niv2: De.Construção
        Niv3: Produtos.Catalogados
        Niv4: Catálogos.de.Produtos
      Definição:
        pt: "Catálogo de materiais e produtos construtivos criado pelo construtor para cadastrar os produtos."
        es: "Catálogo de materiales y productos constructivos creado por el constructor para cadastrar los productos usados en la obra."
        en: "Catalog of construction materials and products prepared by the contractor to record all items used in the construction work."
      Elementos:
        categoria.revit: "[ OST_Materials : OST_PipeMaterials : OST_DuctInsulations : OST_DuctLinings : OST_FabricationDuctwork ]"
        classe.ifc: "[ IfcMaterial : IfcPipeSegment : IfcPipeFitting ]"
      Códigos:
        código.abnt: "[ 5I ]"

    - Classe: Vergalhão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Armaduras
        Niv4: Vergalhões
      Definição:
        pt: "Vergalhão para concreto armado."
        es: "Barras de refuerzo para hormigón armado."
        en: "Rebar for reinforced concrete."
      Elementos:
        categoria.revit: "[ OST_Rebar ]"
        classe.ifc: "[ IfcReinforcingBar ]"

    - Classe: Vergalhão.Liso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Armaduras
        Niv4: Vergalhões
      Definição:
        pt: "Vergalhão liso para concreto armado. Geralmente usado quando a aderência não é uma preocupação primordial, como em lajes e pisos. Pode ser em Aço CA-25."
        es: "Barras de refuerzo lisas para hormigón armado. Generalmente se usa cuando la adhesión no es una preocupación principal, como en losas y pisos. Puede ser de acero CA-25."
        en: "Smooth rebar for reinforced concrete. Generally used when adhesion is not a primary concern, such as on slabs and floors. Can be in CA-25 Steel."
      Elementos:
        categoria.revit: "[ OST_Rebar ]"
        classe.ifc: "[ IfcReinforcingBar ]"

    - Classe: Vergalhão.Nervurado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Armaduras
        Niv4: Vergalhões
      Definição:
        pt: "Vergalhão nervurado para concreto armado. Apresentam saliências ao longo de sua superfície, com aderência superior ao concreto. Usados em elementos estruturais sujeitos a cargas elevadas, como vigas e pilares. Podem ser produzidos em Aço CA-50, CA-60 e CA-70."
        es: "Barras de refuerzo nervadas para hormigón armado. Tienen protuberancias a lo largo de su superficie, con una adhesión superior al hormigón. Se utiliza en elementos estructurales sometidos a altas cargas, como vigas y pilares. Se pueden producir en acero CA-50, CA-60 y CA-70."
        en: "Ribbed rebar for reinforced concrete. They have protrusions along their surface, with superior adhesion to concrete. Used in structural elements subject to high loads, such as beams and columns. They can be produced in CA-50, CA-60 and CA-70 Steel."
      Elementos:
        categoria.revit: "[ OST_Rebar ]"
        classe.ifc: "[ IfcReinforcingBar ]"

    - Classe: Vergalhão.GG70
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Armaduras
        Niv4: Vergalhões
      Definição:
        pt: "Vergalhão produzido pela Gerdau. O GG 70 se destaca como uma solução de alta performance que redefine os padrões estruturais, oferecendo mais resistência, produtividade e racionalização de recursos. É produzido em Aço CA-70."
        es: "Barras de refuerzo producidas por Gerdau. El GG 70 se destaca como una solución de alto rendimiento que redefine los estándares estructurales, ofreciendo más resistencia, productividad y racionalización de recursos. Está fabricado en acero CA-70."
        en: "Rebar produced by Gerdau. The GG 70 stands out as a high-performance solution that redefines structural standards, offering more strength, productivity and resource rationalization. It is made of CA-70 Steel."
      Elementos:
        categoria.revit: "[ OST_Rebar ]"
        classe.ifc: "[ IfcReinforcingBar ]"

    - Classe: Estribo.Retangular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Armaduras
        Niv4: Estribos
      Definição:
        pt: "Estribo para resistir esforços cortantes e manter vergalhões na posição. Garantem distribuição uniforme dos esforços."
        es: "Estribo para resistir las fuerzas de corte y mantener las barras de refuerzo en su posición. Aseguran una distribución uniforme de los esfuerzos."
        en: "Stirrup to resist cutting forces and keep rebar in position. They ensure even distribution of efforts."
      Elementos:
        categoria.revit: "[ OST_Rebar ]"
        classe.ifc: "[ IfcReinforcingBar ]"

    - Classe: Estribo.Circular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Armaduras
        Niv4: Estribos
      Definição:
        pt: "Estribo usado em fôrmas circulares e tubulões."
        es: "Estribo utilizado en encofrados circulares y tuberías."
        en: "Stirrup used in circular formwork and pipes."
      Elementos:
        categoria.revit: "[ OST_Rebar ]"
        classe.ifc: "[ IfcReinforcingBar ]"

    - Classe: Estribo.Diagonal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Armaduras
        Niv4: Estribos
      Definição:
        pt: "Estribo que aumenta a resistência contra esforços diagonais em vigas e pilares."
        es: "Estribo que aumenta la resistencia a los esfuerzos diagonales en vigas y pilares."
        en: "Stirrup that increases resistance against diagonal forces in beams and columns."
      Elementos:
        categoria.revit: "[ OST_Rebar ]"
        classe.ifc: "[ IfcReinforcingBar ]"

    - Classe: Estribo.Helicoidal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Armaduras
        Niv4: Estribos
      Definição:
        pt: "Estribo utilizado em estruturas sujeitas a grandes esforços de torção."
        es: "Estribo utilizado en estructuras sometidas a altos esfuerzos de torsión."
        en: "Stirrup used in structures subject to high torsional stress."
      Elementos:
        categoria.revit: "[ OST_Rebar ]"
        classe.ifc: "[ IfcReinforcingBar ]"

    - Classe: Tela.Soldada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Armaduras
        Niv4: Prontas
      Definição:
        pt: "Produzida em aço CA-60 nervurado e aço GG-50. Tela Soldada Nervurada é fornecida em painéis e formada por fios ou barras soldadas em todos os pontos de cruzamento configurando a malha de controle de fissuramento e resistência mecânica."
        es: "Fabricado en acero CA-60 acanalado y acero GG-50. La malla soldada acanalada se suministra en paneles y está formada por alambres o barras soldadas en todos los puntos de cruce, configurando la malla de control de agrietamiento y la resistencia mecánica."
        en: "Made of ribbed CA-60 steel and GG-50 steel. Ribbed Welded Mesh is supplied in panels and formed by welded wires or bars at all crossing points configuring the cracking control mesh and mechanical resistance."
      Elementos:
        categoria.revit: "[ OST_Rebar ]"
        classe.ifc: "[ IfcReinforcingBar ]"

    - Classe: Armadura.APS
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Armaduras
        Niv4: Prontas
      Definição:
        pt: "Armadura pronta soldada (APS). Entregue pronta no canteiro, de acordo com o projeto da obra. As peças são entregues identificadas e de acordo com o cronograma de execução da obra."
        es: "Refuerzo listo soldado (APS). Entregado listo en el sitio, de acuerdo con el proyecto de la obra. Las piezas se entregan identificadas y de acuerdo al cronograma de ejecución de la obra."
        en: "Welded ready reinforcement (APS). Delivered ready at the site, according to the project of the work. The pieces are delivered identified and according to the schedule of execution of the work."
      Elementos:
        categoria.revit: "[ OST_Rebar ]"
        classe.ifc: "[ IfcReinforcingBar ]"

    - Classe: Fôrma.Incorporada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Armaduras
        Niv4: Prontas
      Definição:
        pt: "Fôrma incorporada é produzida com painéis de aço galvanizado de 0,5 mm de espessura com perfurações, entregues com espaçadores plásticos e grampos galvanizados para aplicação permanente que substitui à fôrma convencional temporária, eliminando a etapa de desfôrma."
        es: "El encofrado empotrado se produce con paneles de acero galvanizado de 0,5 mm de espesor con perforaciones, entregados con espaciadores de plástico y abrazaderas galvanizadas para aplicación permanente que reemplaza el encofrado convencional temporal, eliminando el paso de encofrado."
        en: "Built-in formwork is produced with 0.5 mm thick galvanized steel panels with perforations, delivered with plastic spacers and galvanized clamps for permanent application that replaces the temporary conventional formwork, eliminating the formwork step."
      Elementos:
        categoria.revit: "[ OST_Rebar ]"
        classe.ifc: "[ IfcReinforcingBar ]"

    - Classe: Fôrma.Incorporada.APS
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Armaduras
        Niv4: Prontas
      Definição:
        pt: "Fôrma incorporada montada com armadura pronta soldada (APS)."
        es: "Encofrado empotrado montado con armadura soldada (APS)."
        en: "Built-in formwork mounted with welded ready reinforcement (APS)."
      Elementos:
        categoria.revit: "[ OST_Rebar ]"
        classe.ifc: "[ IfcReinforcingBar ]"

    - Classe: Coluna.Viga.Soldada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Sustentação
        Niv4: Soldados
      Definição:
        pt: "Perfil metálico soldado para Coluna e Viga (CVS). São perfis metálicos estruturais formados pela união de chapas de aço conectadas com soldagem."
        es: "Perfil metálico soldado para columna y viga (CVS). Son perfiles metálicos estructurales formados por la unión de placas de acero conectadas con soldadura."
        en: "Welded metal profile for Column and Beam (CVS). They are structural metal profiles formed by joining steel plates connected with welding."
      Elementos:
        categoria.revit: "[ OST_StructuralColumns : OST_StructuralFraming ]"
        classe.ifc: "[ IfcColumn : IfcBeam ]"

    - Classe: Coluna.Soldada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Sustentação
        Niv4: Soldados
      Definição:
        pt: "Perfil metálico soldado para Coluna (CS). São perfis metálicos estruturais formados pela união de chapas de aço conectadas com soldagem."
        es: "Perfil metálico soldado para columna (CS). Son perfiles metálicos estructurales formados por la unión de placas de acero conectadas con soldadura."
        en: "Welded metal profile for Column (CS). They are structural metal profiles formed by joining steel plates connected with welding."
      Elementos:
        categoria.revit: "[ OST_StructuralColumns ]"
        classe.ifc: "[ IfcColumn ]"

    - Classe: Viga.Soldada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Sustentação
        Niv4: Soldados
      Definição:
        pt: "Perfil metálico soldado para Vigas (VS). São perfis metálicos estruturais formados pela união de chapas de aço conectadas com soldagem."
        es: "Perfil metálico soldado para vigas (VS). Son perfiles metálicos estructurales formados por la unión de placas de acero conectadas con soldadura."
        en: "Welded metal profile for Beams (VS). They are structural metal profiles formed by joining steel plates connected with welding."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Perfil.Laminado.I
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Sustentação
        Niv4: Laminados
      Definição:
        pt: "Perfil laminado a quente de aço aquecido e moldado por rolos industriais em formato I de abas paralelas com comprimentos de 6 a 12 m."
        es: "Perfil laminado en caliente fabricado en acero calentado y conformado por rodillos industriales en forma de I con láminas paralelas con longitudes de 6 a 12 m."
        en: "Hot-rolled profile made of heated steel and shaped by industrial rollers in I-shape with parallel flaps with lengths from 6 to 12 m."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Perfil.Laminado.HP
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Sustentação
        Niv4: Laminados
      Definição:
        pt: "Perfil laminado a quente de aço aquecido e moldado por rolos industriais em formato HP de abas paralelas com comprimentos de 6 a 12 m."
        es: "Perfil laminado en caliente fabricado en acero calentado y conformado por rodillos industriales en formato HP con láminas paralelas con longitudes de 6 a 12 m."
        en: "Hot-rolled profile made of heated steel and shaped by industrial rollers in HP format with parallel flaps with lengths from 6 to 12 m."
      Elementos:
        categoria.revit: "[ OST_StructuralColumns : OST_StructuralFraming ]"
        classe.ifc: "[ IfcColumn : IfcBeam ]"

    - Classe: Perfil.Laminado.W
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Sustentação
        Niv4: Laminados
      Definição:
        pt: "Perfil laminado a quente de aço aquecido e moldado por rolos industriais em formato W de abas paralelas com comprimentos de 6 a 12 m."
        es: "Perfil laminado en caliente fabricado en acero calentado y conformado por rodillos industriales en forma de W con láminas paralelas con longitudes de 6 a 12 m."
        en: "Hot-rolled profile made of heated steel and shaped by W-shaped industrial rollers with parallel flaps with lengths from 6 to 12 m."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Cantoneira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Perfis.LSTUZ
        Niv4: Perfis.L
      Definição:
        pt: "Perfil laminado a quente de aço aquecido e moldado por rolos industriais em formato L de abas iguais."
        es: "Perfil laminado en caliente de acero calentado y conformado por rodillos industriales en forma de L con láminas iguales."
        en: "Hot-rolled profile of heated steel and shaped by industrial rollers in L shape with equal flaps."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Cantoneira.Abas.Desiguais
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Perfis.LSTUZ
        Niv4: Perfis.L
      Definição:
        pt: "Perfil laminado a quente de aço aquecido e moldado por rolos industriais em formato L de abas desiguais."
        es: "Perfil laminado en caliente de acero calentado y conformado por rodillos industriales en forma de L con láminas irregulares."
        en: "Hot-rolled profile of heated steel and shaped by industrial rollers in L shape with uneven flaps."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Perfil.Sigma
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Perfis.LSTUZ
        Niv4: Perfis.S
      Definição:
        pt: "Perfil laminado a quente de aço aquecido e moldado por rolos industriais em formato S (Sigma)."
        es: "Perfil laminado en caliente de acero calentado y conformado por rodillos industriales en forma de S (Sigma)."
        en: "Hot-rolled profile of steel heated and shaped by industrial rollers in S-format (Sigma)."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Perfil.T
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Perfis.LSTUZ
        Niv4: Perfis.T
      Definição:
        pt: "Perfil laminado a quente de aço aquecido e moldado por rolos industriais em formato T."
        es: "Perfil laminado en caliente de acero calentado y conformado por rodillos industriales en forma de T."
        en: "Hot-rolled profile of heated steel and shaped by industrial T-shaped rollers."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Perfil.U
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Perfis.LSTUZ
        Niv4: Perfis.U
      Definição:
        pt: "Perfil laminado a quente de aço aquecido e moldado por rolos industriais em formato U."
        es: "Perfil de acero laminado en caliente calentado y moldeado por rodillos industriales en forma de U."
        en: "Hot-rolled profile of steel heated and molded by industrial U-shaped rollers."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Perfil.UE
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Perfis.LSTUZ
        Niv4: Perfis.U
      Definição:
        pt: "Perfil laminado a quente de aço aquecido e moldado por rolos industriais em formato U enrijecido."
        es: "Perfil de acero laminado en caliente calentado y moldeado por rodillos industriales en forma de U endurecida."
        en: "Hot-rolled profile of heated steel and shaped by hardened U-shaped industrial rollers."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Perfil.Z
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Perfis.LSTUZ
        Niv4: Perfis.Z
      Definição:
        pt: "Perfil laminado a quente de aço aquecido e moldado por rolos industriais em formato Z."
        es: "Perfil de acero laminado en caliente calentado y moldeado por rodillos industriales en forma de Z."
        en: "Hot-rolled profile of heated steel and shaped by industrial rollers in Z shape."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Seção.Circular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Perfis.LSTUZ
        Niv4: Perfis.Tubulares
      Definição:
        pt: "Perfil tubular de seção circular."
        es: "Perfil tubular de sección circular."
        en: "Circular section tubular profile."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Seção.Quadrada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Perfis.LSTUZ
        Niv4: Perfis.Tubulares
      Definição:
        pt: "Perfil tubular de seção quadrada."
        es: "Perfil tubular de sección cuadrada."
        en: "Square section tubular profile."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Seção.Retangular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Perfis.LSTUZ
        Niv4: Perfis.Tubulares
      Definição:
        pt: "Perfil tubular de seção retangular."
        es: "Perfil tubular de sección rectangular."
        en: "Tubular profile with rectangular section."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Placa.de.Base
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Emplacados
        Niv4: Placas
      Definição:
        pt: "Placa de base"
        es: "Placa base"
        en: "Base Plate"
      Elementos:
        categoria.revit: "[ OST_StructConnectionPlates ]"
        classe.ifc: "[ IfcMemberPLATE ]"

    - Classe: Placa.Enrijecedora
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Emplacados
        Niv4: Placas
      Definição:
        pt: "Placa de interface aço-concreto"
        es: "Placa de interfaz acero-hormigón"
        en: "Steel-concrete interface plate"
      Elementos:
        categoria.revit: "[ OST_StructuralStiffener ]"
        classe.ifc: "[ IfcMemberSTIFFENING_RIB ]"

    - Classe: Placa.de.Interface
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Emplacados
        Niv4: Placas
      Definição:
        pt: "Placa de interface aço-concreto"
        es: "Placa de interfaz acero-hormigón"
        en: "Steel-concrete interface plate"
      Elementos:
        categoria.revit: "[ OST_StructConnectionPlates ]"
        classe.ifc: "[ IfcMemberPLATE ]"

    - Classe: Placa.de.Emenda
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Emplacados
        Niv4: Placas
      Definição:
        pt: "Placa de emenda para unir peças metálicas"
        es: "Placa de empalme para unir piezas metálicas"
        en: "Splice plate for joining metal parts"
      Elementos:
        categoria.revit: "[ OST_StructConnectionPlates ]"
        classe.ifc: "[ IfcMemberPLATE ]"

    - Classe: Placa.de.Fechamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Emplacados
        Niv4: Placas
      Definição:
        pt: "Placa para fechamento "
        es: "Placa para cierre"
        en: "Plate for closure"
      Elementos:
        categoria.revit: "[ OST_StructConnectionPlates ]"
        classe.ifc: "[ IfcMemberPLATE ]"

    - Classe: Placa.de.Mísula
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Emplacados
        Niv4: Placas
      Definição:
        pt: "Placa para conectar a coluna e a viga do pórtico de um galpão metálico."
        es: "Placa para conectar la columna y la viga del pórtico de un cobertizo metálico."
        en: "Plate to connect the column and the girder of the gantry of a metal shed."
      Elementos:
        categoria.revit: "[ OST_StructConnectionPlates ]"
        classe.ifc: "[ IfcMemberPLATE ]"

    - Classe: Placa.de.Cumeeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Emplacados
        Niv4: Placas
      Definição:
        pt: "Placa para conectar as vigas do pórtico de um galpão metálico."
        es: "Placa para conectar las vigas de pórtico de un cobertizo metálico."
        en: "Plate to connect the gantry beams of a metal shed."
      Elementos:
        categoria.revit: "[ OST_StructConnectionPlates ]"
        classe.ifc: "[ IfcMemberPLATE ]"

    - Classe: Placa.Gusset
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Emplacados
        Niv4: Placas
      Definição:
        pt: "Placa Gusset é usada para conectar barras diagonais, montantes e banzos em nós de treliças metálicas."
        es: "Placa Gusset é usada para conectar barras diagonales, montantes y bridas en nudos de cerchas metálicas."
        en: "Gusset plate is used to connect diagonal bars, uprights and flanges in metal truss nodes."
      Elementos:
        categoria.revit: "[ OST_StructConnectionPlates ]"
        classe.ifc: "[ IfcMemberPLATE ]"

    - Classe: SteelDeck.Trapezoidal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Chapas
        Niv4: SteelDecks
      Definição:
        pt: "Sistema SteelDeck para laje de alta resistência, composto por uma chapa de aço perfilada trapezoidal como fôrma para concretagem. Aço ZAR 280. Espessuras de 0,8 mm, 0,95 e 1,25 mm. Comprimento 12 m, Largura de cobertura 0,85 m."
        es: "Sistema SteelDeck para losa de alta resistencia, compuesto por una chapa de acero perfilada trapezoidal a modo de encofrado de hormigón. Acero ZAR 280. Espesores de 0,8 mm, 0,95 y 1,25 mm. Longitud 12 m, Ancho de cubierta 0,85 m."
        en: "SteelDeck system for high-strength slab, consisting of a trapezoidal profiled steel sheet as a concrete formwork. ZAR 280 steel. Thicknesses of 0.8 mm, 0.95 and 1.25 mm. Length 12 m, Cover width 0.85 m."
      Elementos:
        categoria.revit: "[ OST_Floors ]"
        classe.ifc: "[ IfcSlab ]"

    - Classe: Barra.Redonda
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Barras
        Niv4: Barras.Laminadas
      Definição:
        pt: "Barra laminada redonda"
        es: "Barra laminada redonda"
        en: "Round Rolled Bar"
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Barra.Quadrada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Barras
        Niv4: Barras.Laminadas
      Definição:
        pt: "Barra laminada quadrada"
        es: "Barra laminada cuadrada"
        en: "Square Rolled Bar"
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Barra.Hexagonal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Barras
        Niv4: Barras.Laminadas
      Definição:
        pt: "Barra laminada hexagonal"
        es: "Barra laminada hexagonal"
        en: "Hexagonal Rolled Bar"
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Barra.Chata
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Barras
        Niv4: Barras.Laminadas
      Definição:
        pt: "Barra chata"
        es: "Barra plana"
        en: "Flat bar"
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Barra.Trefilada.Redonda
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Barras
        Niv4: Barras.Trefiladas
      Definição:
        pt: "Barra redonda trefilada"
        es: "Barra trefilada redonda"
        en: "Drawn round bar"
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Barra.Trefilada.Quadrada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Barras
        Niv4: Barras.Trefiladas
      Definição:
        pt: "Barra quadrada trefilada"
        es: "Barra trefilada cuadrada"
        en: "Drawn square bar"
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Barra.Trefilada.Hexagonal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Barras
        Niv4: Barras.Trefiladas
      Definição:
        pt: "Barra redonda trefilada"
        es: "Barra trefilada hexagonal"
        en: "Drawn round bar"
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Barra.Contraventamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Barras
        Niv4: Barras.Contraventamentos
      Definição:
        pt: "Barra de um contraventamento."
        es: "Barra de um arriostramiento."
        en: "Bar of a bracing."
      Elementos:
        categoria.revit: "[ OST_HorizontalBracing : OST_VerticalBracing ]"
        classe.ifc: "[ IfcMemberBRACE ]"

    - Classe: Barra.Comprimida
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Barras
        Niv4: Barras.Contraventamentos
      Definição:
        pt: "Barra comprimida de um contraventamento."
        es: "Barra comprimida de um arriostramiento."
        en: "Compressed bar of a bracing."
      Elementos:
        categoria.revit: "[ OST_HorizontalBracing : OST_VerticalBracing ]"
        classe.ifc: "[ IfcMemberBRACE ]"

    - Classe: Barra.Tracionada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Barras
        Niv4: Barras.Contraventamentos
      Definição:
        pt: "Barra tracionada de um contraventamento."
        es: "Barra tracionada de um arriostramiento."
        en: "Traction bar of a bracing."
      Elementos:
        categoria.revit: "[ OST_HorizontalBracing : OST_VerticalBracing ]"
        classe.ifc: "[ IfcMemberBRACE ]"

    - Classe: Barra.Montante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Barras
        Niv4: Barras.Montantes
      Definição:
        pt: "Barra montante uma estrutura."
        es: "Barra montante de una cercha."
        en: "Slash upstream a structure."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcMemberMULLION ]"

    - Classe: Barra.Diagonal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Barras
        Niv4: Barras.Diagonais
      Definição:
        pt: "Barra diagonal uma estrutura."
        es: "Barra diagonal de una estructura."
        en: "Diagonal bar a structure."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcMemberBRACE ]"

    - Classe: Banzo.Superior
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Barras
        Niv4: Banzos
      Definição:
        pt: "Banzo superior de uma treliça."
        es: "Banzo superior de na estructura."
        en: "Top sting of a truss."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcMemberCHORD ]"

    - Classe: Banzo.Inferior
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Barras
        Niv4: Banzos
      Definição:
        pt: "Banzo inferior de uma treliça."
        es: "Banzo inferior de una estructura."
        en: "Lower flange of a truss."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcMemberCHORD ]"

    - Classe: ContraVentamento.Horizontal.Diagonal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: ContraVentamentos
        Niv4: ContraVentamentos.Horizontais
      Definição:
        pt: "Contraventamento Diagonal horizontal. Contraventamentos aumentam a rigidez global da estrutura metálica e ajudam a reduzir o peso e a eficiência das peças."
        es: "Arriostramiento diagonal horizontal. El refuerzo aumenta la rigidez general de la estructura metálica y ayuda a reducir el peso y la eficiencia de las piezas."
        en: "Horizontal Diagonal Bracing. Bracing increases the overall rigidity of the metal structure and helps reduce the weight and efficiency of the parts."
      Elementos:
        categoria.revit: "[ OST_HorizontalBracing ]"
        classe.ifc: "[ IfcMemberBRACE ]"

    - Classe: ContraVentamento.Horizontal.X
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: ContraVentamentos
        Niv4: ContraVentamentos.Horizontais
      Definição:
        pt: "Contraventamento Cruzado horizontal. Contraventamentos aumentam a rigidez global da estrutura metálica e ajudam a reduzir o peso e a eficiência das peças."
        es: "Arriostramiento transversal X horizontal. El refuerzo aumenta la rigidez general de la estructura metálica y ayuda a reducir el peso y la eficiencia de las piezas."
        en: "Horizontal Cross Bracing. Bracing increases the overall rigidity of the metal structure and helps reduce the weight and efficiency of the parts."
      Elementos:
        categoria.revit: "[ OST_HorizontalBracing ]"
        classe.ifc: "[ IfcMemberBRACE ]"

    - Classe: ContraVentamento.Horizontal.K
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: ContraVentamentos
        Niv4: ContraVentamentos.Horizontais
      Definição:
        pt: "Contraventamento K horizontal. Contraventamentos aumentam a rigidez global da estrutura metálica e ajudam a reduzir o peso e a eficiência das peças."
        es: "Arriostramiento horizontal K. El refuerzo aumenta la rigidez general de la estructura metálica y ayuda a reducir el peso y la eficiencia de las piezas."
        en: "Horizontal bracing K. Bracing increases the overall rigidity of the metal structure and helps reduce the weight and efficiency of the parts."
      Elementos:
        categoria.revit: "[ OST_HorizontalBracing ]"
        classe.ifc: "[ IfcMemberBRACE ]"

    - Classe: ContraVentamento.Horizontal.V
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: ContraVentamentos
        Niv4: ContraVentamentos.Horizontais
      Definição:
        pt: "Contraventamento V horizontal. Contraventamentos aumentam a rigidez global da estrutura metálica e ajudam a reduzir o peso e a eficiência das peças."
        es: "Arriostramiento horizontal en V. El refuerzo aumenta la rigidez general de la estructura metálica y ayuda a reducir el peso y la eficiencia de las piezas."
        en: "Horizontal V bracing. Bracing increases the overall rigidity of the metal structure and helps reduce the weight and efficiency of the parts."
      Elementos:
        categoria.revit: "[ OST_HorizontalBracing ]"
        classe.ifc: "[ IfcMemberBRACE ]"

    - Classe: ContraVentamento.Horizontal.VI
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: ContraVentamentos
        Niv4: ContraVentamentos.Horizontais
      Definição:
        pt: "Contraventamento V invertido horizontal. Contraventamentos aumentam a rigidez global da estrutura metálica e ajudam a reduzir o peso e a eficiência das peças."
        es: "Arriostramiento horizontal en V invertido. El refuerzo aumenta la rigidez general de la estructura metálica y ayuda a reducir el peso y la eficiencia de las piezas."
        en: "Horizontal inverted V bracing. Bracing increases the overall rigidity of the metal structure and helps reduce the weight and efficiency of the parts."
      Elementos:
        categoria.revit: "[ OST_HorizontalBracing ]"
        classe.ifc: "[ IfcMemberBRACE ]"

    - Classe: ContraVentamento.Horizontal.Delta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: ContraVentamentos
        Niv4: ContraVentamentos.Horizontais
      Definição:
        pt: "Contraventamento Delta horizontal. Contraventamentos aumentam a rigidez global da estrutura metálica e ajudam a reduzir o peso e a eficiência das peças."
        es: "Arriostramiento Delta horizontal. El refuerzo aumenta la rigidez general de la estructura metálica y ayuda a reducir el peso y la eficiencia de las piezas."
        en: "Horizontal Delta bracing. Bracing increases the overall rigidity of the metal structure and helps reduce the weight and efficiency of the parts."
      Elementos:
        categoria.revit: "[ OST_HorizontalBracing ]"
        classe.ifc: "[ IfcMemberBRACE ]"

    - Classe: ContraVentamento.Vertical
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: ContraVentamentos
        Niv4: ContraVentamentos.Verticais
      Definição:
        pt: "Contraventamento Diagonal vertical. Contraventamentos aumentam a rigidez global da estrutura metálica e ajudam a reduzir o peso e a eficiência das peças."
        es: "Arriostramiento diagonal vertical. El refuerzo aumenta la rigidez general de la estructura metálica y ayuda a reducir el peso y la eficiencia de las piezas."
        en: "Vertical Diagonal Bracing. Bracing increases the overall rigidity of the metal structure and helps reduce the weight and efficiency of the parts."
      Elementos:
        categoria.revit: "[ OST_VerticalBracing ]"
        classe.ifc: "[ IfcMemberBRACE ]"

    - Classe: ContraVentamento.Vertical.X
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: ContraVentamentos
        Niv4: ContraVentamentos.Verticais
      Definição:
        pt: "Contraventamento Cruzado vertical. Contraventamentos aumentam a rigidez global da estrutura metálica e ajudam a reduzir o peso e a eficiência das peças."
        es: "Arriostramiento transversal X vertical. El refuerzo aumenta la rigidez general de la estructura metálica y ayuda a reducir el peso y la eficiencia de las piezas."
        en: "Vertical Cross Bracing. Bracing increases the overall rigidity of the metal structure and helps reduce the weight and efficiency of the parts."
      Elementos:
        categoria.revit: "[ OST_VerticalBracing ]"
        classe.ifc: "[ IfcMemberBRACE ]"

    - Classe: ContraVentamento.Vertical.K
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: ContraVentamentos
        Niv4: ContraVentamentos.Verticais
      Definição:
        pt: "Contraventamento K vertical. Contraventamentos aumentam a rigidez global da estrutura metálica e ajudam a reduzir o peso e a eficiência das peças."
        es: "Arriostramiento vertical K. El refuerzo aumenta la rigidez general de la estructura metálica y ayuda a reducir el peso y la eficiencia de las piezas."
        en: "Vertical K bracing. Bracing increases the overall rigidity of the metal structure and helps reduce the weight and efficiency of the parts."
      Elementos:
        categoria.revit: "[ OST_VerticalBracing ]"
        classe.ifc: "[ IfcMemberBRACE ]"

    - Classe: ContraVentamento.Vertical.V
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: ContraVentamentos
        Niv4: ContraVentamentos.Verticais
      Definição:
        pt: "Contraventamento V vertical. Contraventamentos aumentam a rigidez global da estrutura metálica e ajudam a reduzir o peso e a eficiência das peças."
        es: "Arriostramiento vertical en V. El refuerzo aumenta la rigidez general de la estructura metálica y ayuda a reducir el peso y la eficiencia de las piezas."
        en: "Vertical V bracing. Bracing increases the overall rigidity of the metal structure and helps reduce the weight and efficiency of the parts."
      Elementos:
        categoria.revit: "[ OST_VerticalBracing ]"
        classe.ifc: "[ IfcMemberBRACE ]"

    - Classe: ContraVentamento.Vertical.VI
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: ContraVentamentos
        Niv4: ContraVentamentos.Verticais
      Definição:
        pt: "Contraventamento V invertido vertical. Contraventamentos aumentam a rigidez global da estrutura metálica e ajudam a reduzir o peso e a eficiência das peças."
        es: "Arriostramiento vertical en V invertido. El refuerzo aumenta la rigidez general de la estructura metálica y ayuda a reducir el peso y la eficiencia de las piezas."
        en: "Vertical inverted V bracing. Bracing increases the overall rigidity of the metal structure and helps reduce the weight and efficiency of the parts."
      Elementos:
        categoria.revit: "[ OST_VerticalBracing ]"
        classe.ifc: "[ IfcMemberBRACE ]"

    - Classe: ContraVentamento.Vertical.Delta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: ContraVentamentos
        Niv4: ContraVentamentos.Verticais
      Definição:
        pt: "Contraventamento Delta horizontal. Contraventamentos aumentam a rigidez global da estrutura metálica e ajudam a reduzir o peso e a eficiência das peças."
        es: "Arriostramiento Delta horizontal. El refuerzo aumenta la rigidez general de la estructura metálica y ayuda a reducir el peso y la eficiencia de las piezas."
        en: "Horizontal Delta bracing. Bracing increases the overall rigidity of the metal structure and helps reduce the weight and efficiency of the parts."
      Elementos:
        categoria.revit: "[ OST_VerticalBracing ]"
        classe.ifc: "[ IfcMemberBRACE ]"

    - Classe: ContraVentamento.Cabo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: ContraVentamentos
        Niv4: ContraVentamentos.Cabos
      Definição:
        pt: " Contraventamento com cabo tensionado. Contraventamentos aumentam a rigidez global da estrutura metálica e ajudam a reduzir o peso e a eficiência das peças."
        es: "Arriostramiento con cable tensado. El refuerzo aumenta la rigidez general de la estructura metálica y ayuda a reducir el peso y la eficiencia de las piezas."
        en: "Bracing with tensioned cable. Bracing increases the overall rigidity of the metal structure and helps reduce the weight and efficiency of the parts."
      Elementos:
        categoria.revit: "[ OST_StructuralTendons ]"
        classe.ifc: "[ IfcMemberBRACE ]"

    - Classe: Treliça.Pratt
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Treliçados
        Niv4: Treliças.Planas
      Definição:
        pt: "Treliça de banzos paralelos com diagonais inclinadas para baixo no sentido do centro."
        es: "Cercha de bridas paralelas con diagonales inclinadas hacia abajo hacia el centro."
        en: "Truss of parallel flanges with diagonals sloping downwards towards the center."
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcElementAssemblyTRUSS ]"

    - Classe: Treliça.Howe
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Treliçados
        Niv4: Treliças.Planas
      Definição:
        pt: "Treliça de banzos paralelos com diagonais inclinadas para cima no sentido do centro."
        es: "Cercha de bridas paralelas con diagonales inclinadas hacia arriba hacia el centro."
        en: "Truss of parallel flanges with diagonals sloping upwards towards the center."
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcElementAssemblyTRUSS ]"

    - Classe: Treliça.Warren
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Treliçados
        Niv4: Treliças.Planas
      Definição:
        pt: "Treliça de banzos paralelos com diagonais formando triângulos equiláteros ou isósceles."
        es: "Entramado de bridas paralelas con diagonales formando triángulos equiláteros o isósceles."
        en: "Lattice of parallel flanges with diagonals forming equilateral or isosceles triangles."
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcElementAssemblyTRUSS ]"

    - Classe: Treliça.Fink
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Treliçados
        Niv4: Treliças.Planas
      Definição:
        pt: "Treliça de banzos inclinados com diagonais em W ou M."
        es: "Cercha con bridas inclinadas con diagonales W o M."
        en: "Truss with sloping flanges with W or M diagonals."
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcElementAssemblyTRUSS ]"

    - Classe: Treliça.Vierendeel
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Treliçados
        Niv4: Treliças.Planas
      Definição:
        pt: "Treliça de maior altura e sem diagonais. Formada por retânculos ou quadrados rígidos."
        es: "Cercha con mayor altura y sin diagonales. Formado por rectáculos rígidos o cuadrados."
        en: "Truss with greater height and no diagonals. Formed by rigid rectacles or squares."
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcElementAssemblyTRUSS ]"

    - Classe: Tesoura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Treliçados
        Niv4: Treliças.Planas
      Definição:
        pt: "Treliça plana de banzos inclinados para telhados residenciais."
        es: "Cercha plana de bridas inclinadas para techos residenciales."
        en: "Flat truss of sloping flanges for residential roofs."
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcElementAssemblyTRUSS ]"

    - Classe: Treliça.Ponte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Treliçados
        Niv4: Treliças.Planas
      Definição:
        pt: "Treliça plana de banzos paralelos para pontes."
        es: "Cercha plana con bridas paralelas para puentes."
        en: "Flat truss with parallel flanges for bridges."
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcElementAssemblyTRUSS ]"

    - Classe: Treliça.Espacial.Reticulada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Treliçados
        Niv4: Treliças.Espaciais
      Definição:
        pt: "Treliça espacial formada por duas ou mais camadas de barras iguais dispostas em malha quadrada ou retangular."
        es: "Cercha espacial formada por dos o más capas de barras iguales dispuestas en una malla cuadrada o rectangular."
        en: "Spatial truss formed by two or more layers of equal bars arranged in a square or rectangular mesh."
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcElementAssemblyTRUSS ]"

    - Classe: Treliça.Espacial.Geodésica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Treliçados
        Niv4: Treliças.Espaciais
      Definição:
        pt: "Treliça espacial formada como uma cúpula geodésica de triânculos equiláteros ou quase equiláteros."
        es: "Cercha espacial formada como una cúpula geodésica de triángulos equiláteros o casi equiláteros."
        en: "Spatial truss formed as a geodesic dome of equilateral or near-equilateral triangles."
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcElementAssemblyTRUSS ]"

    - Classe: Treliça.Espacial.Arqueada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Treliçados
        Niv4: Treliças.Espaciais
      Definição:
        pt: "Treliça espacial formada como uma abóbada ou curvaturas de triânculos equiláteros ou quase equiláteros."
        es: "Cercha espacial formada como bóveda o curvaturas de tricculles equiláteros o casi equiláteros."
        en: "Spatial truss formed as a vault or curvatures of equilateral or near-equilateral tricculles."
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcElementAssemblyTRUSS ]"

    - Classe: Treliça.Espacial.Piramidal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Treliçados
        Niv4: Treliças.Espaciais
      Definição:
        pt: "Treliça espacial formada por módulos espaciais piramidais de barras iguais."
        es: "Cercha espacial formada por módulos espaciales piramidales de barras iguales."
        en: "Spatial truss formed by pyramidal spatial modules of equal bars."
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcElementAssemblyTRUSS ]"

    - Classe: Treliça.Espacial.Octaédrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Treliçados
        Niv4: Treliças.Espaciais
      Definição:
        pt: "Treliça espacial formada por módulos espaciais de octaedros de barras iguais."
        es: "Cercha espacial formada por módulos espaciales de octaedros de barras iguales."
        en: "Spatial truss formed by spatial modules of octahedra of equal bars."
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcElementAssemblyTRUSS ]"

    - Classe: Treliça.Espacial.Híbrida
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Treliçados
        Niv4: Treliças.Espaciais
      Definição:
        pt: "Treliça de módulos espaciais de formação mista de barras iguais."
        es: "Armadura de módulos espaciales de formación mixta de barras iguales."
        en: "Truss of space modules of mixed formation of equal bars."
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcElementAssemblyTRUSS ]"

    - Classe: Ancora.Estrutural
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Tensionadas
        Niv4: Ancoras
      Definição:
        pt: "Elemento de acoragem"
        es: "Elemento de anclaje"
        en: "Anchoring element"
      Elementos:
        categoria.revit: "[ OST_StructConnectionAnchors ]"
        classe.ifc: "[ IfcMechanicalFastenerBOLT ]"

    - Classe: Conector.Estrutural
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Tensionadas
        Niv4: Ancoras
      Definição:
        pt: "Elemento de conector"
        es: "Elemento conector"
        en: "Connector element"
      Elementos:
        categoria.revit: "[ OST_StructConnectionAnchors ]"
        classe.ifc: "[ IfcMechanicalFastenerBOLT ]"

    - Classe: Ancoragem.de.Estai
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Tensionadas
        Niv4: Ancoras
      Definição:
        pt: "Ancoragem de Estai"
        es: "Anclaje del cabo de sustentación o suspensión."
        en: "Estai Anchoring"
      Elementos:
        categoria.revit: "[ OST_StructuralTendons ]"
        classe.ifc: "[ IfcTendonAnchor ]"

    - Classe: Ancoragem.Acoplador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Tensionadas
        Niv4: Ancoras
      Definição:
        pt: "Ancoragem Acoplador"
        es: "Acoplador de anclaje"
        en: "Anchor Coupler"
      Elementos:
        categoria.revit: "[ OST_StructuralTendons ]"
        classe.ifc: "[ IfcTendonAnchorCOUPLER ]"

    - Classe: Ancoragem.Extremo.Fixo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Tensionadas
        Niv4: Ancoras
      Definição:
        pt: "Ancoragem Extremo Fixo"
        es: "Anclaje extremo fijo"
        en: "Fixed Extreme Anchorage"
      Elementos:
        categoria.revit: "[ OST_StructuralTendons ]"
        classe.ifc: "[ IfcTendonAnchorFIXED_END ]"

    - Classe: Ancoragem.Extremo.Tensionado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Tensionadas
        Niv4: Ancoras
      Definição:
        pt: "Ancoragem Extremo Tensionado"
        es: "Anclaje tensado extremo"
        en: "Extreme Tensioned Anchor"
      Elementos:
        categoria.revit: "[ OST_StructuralTendons ]"
        classe.ifc: "[ IfcTendonAnchorTENSIONING_END ]"

    - Classe: Estai
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Tensionadas
        Niv4: Tensores
      Definição:
        pt: "Estai"
        es: "Cabo de sustentación o suspensión."
        en: "Stay"
      Elementos:
        categoria.revit: "[ OST_StructuralTendons ]"
        classe.ifc: "[ IfcTendon ]"

    - Classe: Tensor.Barra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Tensionadas
        Niv4: Tensores
      Definição:
        pt: "Tensor Barra"
        es: "Barra tensora"
        en: "Tensioner Bar"
      Elementos:
        categoria.revit: "[ OST_StructuralTendons ]"
        classe.ifc: "[ IfcTendonBAR ]"

    - Classe: Tensor.Revestido
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Tensionadas
        Niv4: Tensores
      Definição:
        pt: "Tensor Revestido"
        es: "Tensor recubierto"
        en: "Coated Tensioner"
      Elementos:
        categoria.revit: "[ OST_StructuralTendons ]"
        classe.ifc: "[ IfcTendonCOATED ]"

    - Classe: Tensor.Bainha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Tensionadas
        Niv4: Tensores
      Definição:
        pt: "Tensor Bainha"
        es: "Funda del tensor"
        en: "Tensioner Sheath"
      Elementos:
        categoria.revit: "[ OST_StructuralTendons ]"
        classe.ifc: "[ IfcTendonConduit ]"

    - Classe: Tensor.Bainha.Acoplador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Tensionadas
        Niv4: Tensores
      Definição:
        pt: "Tensor Bainha Acoplador"
        es: "Acoplador de vaina tensora"
        en: "Tensioner Sheath Coupler"
      Elementos:
        categoria.revit: "[ OST_StructuralTendons ]"
        classe.ifc: "[ IfcTendonConduitCOUPLER ]"

    - Classe: Tensor.Bainha.Diabolo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Tensionadas
        Niv4: Tensores
      Definição:
        pt: "Tensor Bainha Diabolo"
        es: "Tensor de funda Diabolo"
        en: "Diabolo Sheath Tensioner"
      Elementos:
        categoria.revit: "[ OST_StructuralTendons ]"
        classe.ifc: "[ IfcTendonConduitDIABOLO ]"

    - Classe: Tensor.Bainha.Cabo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Tensionadas
        Niv4: Tensores
      Definição:
        pt: "Tensor Bainha Cabo"
        es: "Cable de funda tensor"
        en: "Tensioner Sheath Cable"
      Elementos:
        categoria.revit: "[ OST_StructuralTendons ]"
        classe.ifc: "[ IfcTendonConduitDUCT ]"

    - Classe: Tensor.Injetor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Tensionadas
        Niv4: Tensores
      Definição:
        pt: "Tensor Injetor"
        es: "Tensor del inyector"
        en: "Injector Tensioner"
      Elementos:
        categoria.revit: "[ OST_StructuralTendons ]"
        classe.ifc: "[ IfcTendonConduitGROUTING_DUCT ]"

    - Classe: Tensor.Trombeta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Tensionadas
        Niv4: Tensores
      Definição:
        pt: "Tensor Trombeta"
        es: "Tensor de trompeta"
        en: "Trumpet Tensor"
      Elementos:
        categoria.revit: "[ OST_StructuralTendons ]"
        classe.ifc: "[ IfcTendonConduitTRUMPET ]"

    - Classe: Tensor.Corda
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Tensionadas
        Niv4: Tensores
      Definição:
        pt: "Tensor Corda"
        es: "Tensor de cuerda"
        en: "Rope Tensioner"
      Elementos:
        categoria.revit: "[ OST_StructuralTendons ]"
        classe.ifc: "[ IfcTendonSTRAND ]"

    - Classe: Tensor.Fio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Tensionadas
        Niv4: Tensores
      Definição:
        pt: "Tensor Fio"
        es: "Tensor de alambre"
        en: "Wire Tensioner"
      Elementos:
        categoria.revit: "[ OST_StructuralTendons ]"
        classe.ifc: "[ IfcTendonWIRE ]"

    - Classe: Mastro.Estrutural
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Tensionadas
        Niv4: Tensores
      Definição:
        pt: "Mastro Estrutural"
        es: "Mástil estructural"
        en: "Structural Mast"
      Elementos:
        categoria.revit: "[ OST_StructuralColumns ]"
        classe.ifc: "[ IfcColumn ]"

    - Classe: Membrana.Estrutural
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Principal
        Niv3: Tensionadas
        Niv4: Tensores
      Definição:
        pt: "Membrana de fechamento"
        es: "Membrana de cierre"
        en: "Closure membrane"
      Elementos:
        categoria.revit: "[ OST_AreaRein ]"
        classe.ifc: "[ IfcStructuralSurfaceMember ]"

    - Classe: Terça.Cobertura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Secundária
        Niv3: Terças.de.Suporte
        Niv4: Terças
      Definição:
        pt: "Terças para cobertura de estrutura metálica colocadas a 1,50 m para suportar o telhado."
        es: "Correas para cubiertas de estructura metálica colocadas a 1,50 m para soportar la cubierta."
        en: "Purlins for metal structure roofing placed at 1.50 m to support the roof."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Terça.Fachada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Secundária
        Niv3: Terças.de.Suporte
        Niv4: Terças
      Definição:
        pt: "Terças para suporte de elementos de fachada colocadas a 1,50 m para suportar paineis verticais."
        es: "Correas para soportar elementos de fachada colocados a 1,50 m para soportar paneles verticales."
        en: "Purlins to support façade elements placed at 1.50 m to support vertical panels."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Terça.Cartola
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Secundária
        Niv3: Terças.de.Suporte
        Niv4: Terças
      Definição:
        pt: "Terças para suporte de elementos de fachada colocadas a 1,50 m para suportar paineis verticais."
        es: "Correas para soportar elementos de fachada colocados a 1,50 m para soportar paneles verticales."
        en: "Purlins to support façade elements placed at 1.50 m to support vertical panels."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam ]"

    - Classe: Tirante.Beiral
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Secundária
        Niv3: Terças.de.Suporte
        Niv4: Tirantes
      Definição:
        pt: "Conexão metálica na junção entre a viga inclinada (rafter) e a coluna vertical no ponto onde o telhado encontra a parede latera."
        es: "Conexión metálica en la unión entre la viga inclinada y la columna vertical en el punto donde el techo se encuentra con la pared lateral."
        en: "Metal connection at the junction between the inclined beam (rafter) and the vertical column at the point where the roof meets the side wall."
      Elementos:
        categoria.revit: "[ OST_KickerBracing ]"
        classe.ifc: "[ IfcMemberBRACE ]"

    - Classe: Tirante.Terça
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Secundária
        Niv3: Terças.de.Suporte
        Niv4: Tirantes
      Definição:
        pt: "Conexão metálica na junção entre a viga inclinada (rafter) e a terça."
        es: "Conexión metálica en la unión entre la viga inclinada y la correa."
        en: "Metal connection at the junction between the inclined beam (rafter) and the purlin."
      Elementos:
        categoria.revit: "[ OST_KickerBracing ]"
        classe.ifc: "[ IfcMemberBRACE ]"

    - Classe: Tirante.Cumeeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Secundária
        Niv3: Terças.de.Suporte
        Niv4: Tirantes
      Definição:
        pt: "Conexão metálica na junção entre as vigas inclinadas do pórtico."
        es: "Conexión metálica en la unión entre las vigas inclinadas del pórtico."
        en: "Metal connection at the junction between the inclined beams of the gantry."
      Elementos:
        categoria.revit: "[ OST_KickerBracing ]"
        classe.ifc: "[ IfcMemberBRACE ]"

    - Classe: Frechal.Alinhamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Secundária
        Niv3: Terças.de.Suporte
        Niv4: Frechais
      Definição:
        pt: "Frechal de alinhamento de terças."
        es: "Alineación de las correas."
        en: "Alignment of purliners."
      Elementos:
        categoria.revit: "[ OST_StructuralTendons ]"
        classe.ifc: "[ IfcTendon ]"

    - Classe: Painel.Sanduíche.Fachada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Fechamento
        Niv3: Sistemas.Sanduíches
        Niv4: Paineis.Sanduíches
      Definição:
        pt: "Painel Sandwich para fachadas de núcleos em PIR AP revestidos por chapas de aço pré-pintad. Proporcionam acabamento arquitetônico com sistema de encaixe oculto. Fabricados com injeção de espuma em alta pressão garantem uniformidade de isolamento."
        es: "Panel sándwich para fachadas con núcleos PIR AP recubiertos de chapas de acero prepintadas. Proporcionan un acabado arquitectónico con un sistema de herrajes oculto. Fabricados con inyección de espuma a alta presión, garantizan la uniformidad del aislamiento."
        en: "Sandwich panel for facades with PIR AP cores covered by pre-painted steel sheets. They provide architectural finish with a concealed fitting system. Manufactured with high-pressure foam injection, they ensure uniformity of insulation."
      Elementos:
        categoria.revit: "[ OST_Walls : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Painel.Sanduíche.Térmico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Fechamento
        Niv3: Sistemas.Sanduíches
        Niv4: Paineis.Sanduíches
      Definição:
        pt: "Painel Térmico com núcleo EPS atende demandas de isolamento térmico em ambientes que exigem controle de temperatura rigoroso, como frigoríficos e câmaras frias."
        es: "El panel térmico con núcleo de EPS cumple con las demandas de aislamiento térmico en entornos que requieren un estricto control de temperatura, como refrigeradores y cámaras frigoríficas."
        en: "Thermal Panel with EPS core meets thermal insulation demands in environments that require strict temperature control, such as refrigerators and cold rooms."
      Elementos:
        categoria.revit: "[ OST_Walls : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"

    - Classe: Telha.Sanduíche.Zipada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Fechamento
        Niv3: Sistemas.Sanduíches
        Niv4: Telhas.Sanduíches
      Definição:
        pt: "Sistema de telha sanduíche zipada é aplicado em coberturas com baixa inclinação e grandes áreas, oferecendo isolamento térmico e estanqueidade sem a necessidade de furações."
        es: "El sistema de teja sándwich con cremallera se aplica a cubiertas con baja pendiente y grandes superficies, ofreciendo aislamiento térmico y estanqueidad sin necesidad de perforación."
        en: "Zipped sandwich tile system is applied to roofs with low slope and large areas, offering thermal insulation and watertightness without the need for drilling."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoof ]"

    - Classe: Telha.Sanduíche.Ondulada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Fechamento
        Niv3: Sistemas.Sanduíches
        Niv4: Telhas.Sanduíches
      Definição:
        pt: "Telha Ondulada composta por camadas de aço Galvalume e núcleo de PIR, com excelente isolamento térmico e resistência a intempéries, para projetos residenciais e comerciais."
        es: "Lámina Corrugada para Techos compuesta por capas de acero Galvalume y núcleo PIR, con excelente aislamiento térmico y resistencia a la intemperie, para proyectos residenciales y comerciales."
        en: "Corrugated Roofing Sheet composed of layers of Galvalume steel and PIR core, with excellent thermal insulation and weather resistance, for residential and commercial projects."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoof ]"

    - Classe: Telha.Sanduíche.Trapezoidal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Fechamento
        Niv3: Sistemas.Sanduíches
        Niv4: Telhas.Sanduíches
      Definição:
        pt: "Telha sanduíche trapezoidal isotérmica oferece conforto térmico e economia de energia. Com três trapézios tem grande resistência mecânica, ideal para coberturas que demandam maior espaçamento entre terças ajundando a reduzir a estrutura de sustentação."
        es: "La baldosa sándwich trapezoidal isotérmica ofrece confort térmico y ahorro energético. Con tres trapecios, tiene una gran resistencia mecánica, ideal para cubiertas que requieren un mayor espacio entre correas, ayudando a reducir la estructura de soporte."
        en: "Isothermal trapezoidal sandwich tile offers thermal comfort and energy saving. With three trapezoids, it has great mechanical resistance, ideal for roofs that require greater spacing between purlins, helping to reduce the support structure."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoof ]"

    - Classe: Telha.Sanduíche.Solar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Fechamento
        Niv3: Sistemas.Sanduíches
        Niv4: Telhas.Sanduíches
      Definição:
        pt: "Telha sanduíche trapezoidal isotérmica oferece conforto térmico e economia de energia. Com trapézios de formato adaptado para colocação de paineis solares integrados à cobertura."
        es: "La baldosa sándwich trapezoidal isotérmica ofrece confort térmico y ahorro energético. Con trapecios de forma adaptada para la colocación de paneles solares integrados en el techo."
        en: "Isothermal trapezoidal sandwich tile offers thermal comfort and energy saving. With trapezoids of adapted shape for the placement of solar panels integrated into the roof."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoof ]"

    - Classe: Telha.Trapezoidal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Fechamento
        Niv3: Sistemas.Perfilados
        Niv4: Telhas.Perfiladas
      Definição:
        pt: "Telha Trapezoidal"
        es: "Teja trapezoidal"
        en: "Trapezoidal Tile"
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoof ]"

    - Classe: Telha.Ondulada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Fechamento
        Niv3: Sistemas.Perfilados
        Niv4: Telhas.Perfiladas
      Definição:
        pt: "Telha Ondulada composta por camadas de aço Galvalume e núcleo de PIR, com excelente isolamento térmico e resistência a intempéries, para projetos residenciais e comerciais."
        es: "Lámina Corrugada para Techos compuesta por capas de acero Galvalume y núcleo PIR, con excelente aislamiento térmico y resistencia a la intemperie, para proyectos residenciales y comerciales."
        en: "Corrugated Roofing Sheet composed of layers of Galvalume steel and PIR core, with excellent thermal insulation and weather resistance, for residential and commercial projects."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoof ]"

    - Classe: Telha.Zipada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Estrutura.Fechamento
        Niv3: Sistemas.Perfilados
        Niv4: Telhas.Perfiladas
      Definição:
        pt: "Sistema de telha zipada sanduíche é aplicado em coberturas com baixa inclinação e grandes áreas, oferecendo isolamento térmico e estanqueidade sem a necessidade de furações."
        es: "El sistema de teja sándwich con cremallera se aplica a cubiertas con baja pendiente y grandes superficies, ofreciendo aislamiento térmico y estanqueidad sin necesidad de perforación."
        en: "Sandwich zipped tile system is applied to roofs with low slope and large areas, offering thermal insulation and watertightness without the need for drilling."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoof ]"

    - Classe: Chumbador.Interno
      Hierarquia:
        Niv1: Conceitos
        Niv2: Conexão.Estrutural
        Niv3: Fixações
        Niv4: Chumbadores
      Definição:
        pt: "Chumbador localizado na região interna da placa de base"
        es: "Perno de anclaje ubicado en la región interior de la placa base"
        en: "Anchor bolt located in the inner region of the base plate"
      Elementos:
        categoria.revit: "[ OST_StructConnectionBolts ]"
        classe.ifc: "[ IfcMechanicalFastenerANCHORBOLT ]"

    - Classe: Chumbador.Externo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Conexão.Estrutural
        Niv3: Fixações
        Niv4: Chumbadores
      Definição:
        pt: "Chumbador localizado na região externa da placa de base"
        es: "Perno de anclaje ubicado en la región exterior de la placa base"
        en: "Anchor bolt located in the outer region of the base plate"
      Elementos:
        categoria.revit: "[ OST_StructConnectionBolts ]"
        classe.ifc: "[ IfcMechanicalFastenerANCHORBOLT ]"

    - Classe: Parafuso.DIN
      Hierarquia:
        Niv1: Conceitos
        Niv2: Conexão.Estrutural
        Niv3: Fixações
        Niv4: Parafusos
      Definição:
        pt: "Parafuso estrutural norma DIN"
        es: "Perno estructural estándar DIN"
        en: "DIN standard structural bolt"
      Elementos:
        categoria.revit: "[ OST_StructConnectionBolts ]"
        classe.ifc: "[ IfcMechanicalFastenerBOLT ]"

    - Classe: Parafuso.ASTM
      Hierarquia:
        Niv1: Conceitos
        Niv2: Conexão.Estrutural
        Niv3: Fixações
        Niv4: Parafusos
      Definição:
        pt: "Parafuso estrutural ASTM linha pesada"
        es: "Perno estructural de rosca de servicio pesado ASTM"
        en: "ASTM Heavy Duty Thread Structural Bolt"
      Elementos:
        categoria.revit: "[ OST_StructConnectionBolts ]"
        classe.ifc: "[ IfcMechanicalFastenerBOLT ]"

    - Classe: Parafuso.Drywall
      Hierarquia:
        Niv1: Conceitos
        Niv2: Conexão.Estrutural
        Niv3: Fixações
        Niv4: Parafusos
      Definição:
        pt: "Parafuso Drywall"
        es: "Tornillo para paneles de yeso"
        en: "Drywall Screw"
      Elementos:
        categoria.revit: "[ OST_StructConnectionBolts ]"
        classe.ifc: "[ IfcMechanicalFastenerBOLT ]"

    - Classe: Parafuso.Brocante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Conexão.Estrutural
        Niv3: Fixações
        Niv4: Parafusos
      Definição:
        pt: "Parafuso Brocante"
        es: "Tornillo de perforación"
        en: "Drilling Screw"
      Elementos:
        categoria.revit: "[ OST_StructConnectionBolts ]"
        classe.ifc: "[ IfcMechanicalFastenerBOLT ]"

    - Classe: Parafuso.Auto.Atarraxante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Conexão.Estrutural
        Niv3: Fixações
        Niv4: Parafusos
      Definição:
        pt: "Parafuso Autoatarraxante"
        es: "Tornillo autorroscante"
        en: "Self-tapping screw"
      Elementos:
        categoria.revit: "[ OST_StructConnectionBolts ]"
        classe.ifc: "[ IfcMechanicalFastenerBOLT ]"

    - Classe: Pino.de.Cisalhamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Conexão.Estrutural
        Niv3: Fixações
        Niv4: Pinos
      Definição:
        pt: "Pino de cisalhamento para lajes Steel Deck"
        es: "Studs de anclaje para resistir fuerzas cortantes."
        en: "Shear Pin for Steel Deck Slabs"
      Elementos:
        categoria.revit: "[ OST_StructConnectionShearStuds ]"
        classe.ifc: "[ IfcMechanicalFastenerBOLT ]"

    - Classe: Pórtico.Galpão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Tipos.Estruturais
        Niv3: Galpões
        Niv4: Pórticos.de.Galpão
      Definição:
        pt: "Galpão metálico"
        es: "Cobertizo de metal"
        en: "Metal shed"
      Elementos:
        categoria.revit: "[ OST_StructuralColumns : OST_StructuralFraming ]"
        classe.ifc: "[ IfcColumn : IfcBeam ]"

    - Classe: Pórtico.Galpão.e.Anexo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Tipos.Estruturais
        Niv3: Galpões
        Niv4: Pórticos.de.Galpão
      Definição:
        pt: "Galpão metálico de múltiples módulos."
        es: "Cobertizo metálico de múltiples módulos."
        en: "Metal shed of multiple modules."
      Elementos:
        categoria.revit: "[ OST_StructuralColumns : OST_StructuralFraming ]"
        classe.ifc: "[ IfcColumn : IfcBeam ]"

    - Classe: Pórtico.Galpão.Vãos.Múltiplos
      Hierarquia:
        Niv1: Conceitos
        Niv2: Tipos.Estruturais
        Niv3: Galpões
        Niv4: Pórticos.de.Galpão
      Definição:
        pt: "Galpão metálico com anexo adjacente. "
        es: "Cobertizo de metal con anexo adyacente."
        en: "Metal shed with adjacent annex."
      Elementos:
        categoria.revit: "[ OST_StructuralColumns : OST_StructuralFraming ]"
        classe.ifc: "[ IfcColumn : IfcBeam ]"

    - Classe: Aço.Placa.deBase
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Estrutura
        Niv3: Estrutura.Aço
        Niv4: Aço.Fundações
      Definição:
        pt: "Placa de base de aço."
        es: "Placa base de acero."
        en: "Steel base plate."
      Elementos:
        categoria.revit: "[ OST_StructConnectionPlates ]"
        classe.ifc: "[ IfcFooting : IfcMemberPLATE ]"

    - Classe: Aço.Fundação.Canto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Estrutura
        Niv3: Estrutura.Aço
        Niv4: Aço.Fundações
      Definição:
        pt: "Fundação de aço, posicionada nos cantos ou quinas do prédio (fachadas ou lateriais)."
        es: "Cimentación de acero, situada en las esquinas o esquinas del edificio (fachadas o laterales)."
        en: "Steel foundation, positioned in the corners or corners of the building (facades or sides)."
      Elementos:
        categoria.revit: "[ OST_StructuralFoundation ]"
        classe.ifc: "[ IfcFooting : IfcBeam ]"

    - Classe: Aço.Fundação.Interna
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Estrutura
        Niv3: Estrutura.Aço
        Niv4: Aço.Fundações
      Definição:
        pt: "Fundação de aço, posicionada internamente no prédio."
        es: "Cimentación de acero, situada internamente en el edificio."
        en: "Steel foundation, positioned internally in the building."
      Elementos:
        categoria.revit: "[ OST_StructuralFoundation ]"
        classe.ifc: "[ IfcFooting : IfcBeam ]"

    - Classe: Aço.Fundação.Perimetral
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Estrutura
        Niv3: Estrutura.Aço
        Niv4: Aço.Fundações
      Definição:
        pt: "Fundação de aço, posicionada no perímetro do prédio (fachadas ou lateriais)."
        es: "Cimentación de acero, situada en el perímetro del edificio (fachadas o laterales)."
        en: "Steel foundation, positioned on the perimeter of the building (facades or sides)."
      Elementos:
        categoria.revit: "[ OST_StructuralFoundation ]"
        classe.ifc: "[ IfcFooting : IfcBeam ]"

    - Classe: Aço.Coluna.Canto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Estrutura
        Niv3: Estrutura.Aço
        Niv4: Aço.Colunas
      Definição:
        pt: "Coluna de aço, posicionada nos cantos ou quinas do prédio (fachadas ou lateriais)."
        es: "Columna de acero, situada en las esquinas o esquinas del edificio (fachadas o laterales)."
        en: "Steel column, positioned in the corners or corners of the building (facades or sides)."
      Elementos:
        categoria.revit: "[ OST_StructuralColumns ]"
        classe.ifc: "[ IfcColumn : IfcMemberPLATE ]"

    - Classe: Aço.Coluna.Interna
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Estrutura
        Niv3: Estrutura.Aço
        Niv4: Aço.Colunas
      Definição:
        pt: "Coluna de aço, posicionada internamente no prédio."
        es: "Columna de acero, situada en el interior del edificio."
        en: "Steel column, positioned internally in the building."
      Elementos:
        categoria.revit: "[ OST_StructuralColumns ]"
        classe.ifc: "[ IfcColumn : IfcMemberPLATE ]"

    - Classe: Aço.Coluna.Perimetral
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Estrutura
        Niv3: Estrutura.Aço
        Niv4: Aço.Colunas
      Definição:
        pt: "Coluna de aço, posicionada no perímetro do prédio (fachadas ou lateriais)."
        es: "Columna de acero, situada en el perímetro del edificio (fachadas o laterales)."
        en: "Steel column, positioned on the perimeter of the building (facades or sides)."
      Elementos:
        categoria.revit: "[ OST_StructuralColumns ]"
        classe.ifc: "[ IfcColumn : IfcMemberPLATE ]"

    - Classe: Aço.Viga.Canto
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Estrutura
        Niv3: Estrutura.Aço
        Niv4: Aço.Vigas
      Definição:
        pt: "Viga de aço, posicionada nos cantos ou quinas do prédio (fachadas ou lateriais)."
        es: "Viga de acero, situada en las esquinas o esquinas del edificio (fachadas o laterales)."
        en: "Steel beam, positioned at the corners or corners of the building (facades or sides)."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam : IfcMemberPLATE ]"

    - Classe: Aço.Viga.Interna
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Estrutura
        Niv3: Estrutura.Aço
        Niv4: Aço.Vigas
      Definição:
        pt: "Viga de aço, posicionada internamente no prédio."
        es: "Viga de acero, situada en el interior del edificio."
        en: "Steel beam, positioned internally in the building."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam : IfcMemberPLATE ]"

    - Classe: Aço.Viga.Perimetral
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Estrutura
        Niv3: Estrutura.Aço
        Niv4: Aço.Vigas
      Definição:
        pt: "Viga de aço, posicionada no perímetro do prédio (fachadas ou lateriais)."
        es: "Viga de acero, situada en el perímetro del edificio (fachadas o laterales)."
        en: "Steel beam, positioned on the perimeter of the building (facades or sides)."
      Elementos:
        categoria.revit: "[ OST_StructuralFraming ]"
        classe.ifc: "[ IfcBeam : IfcMemberPLATE ]"

    - Classe: Aço.Pórtico
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Estrutura
        Niv3: Estrutura.Aço
        Niv4: Aço.Pórticos
      Definição:
        pt: "Pórtico."
        es: "-2146826242"
        en: "-2146826242"
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcColumn : IfcBeam ]"

    - Classe: Aço.Pórtico.Vierendeel
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Estrutura
        Niv3: Estrutura.Aço
        Niv4: Aço.Pórticos
      Definição:
        pt: "Pórtico de viga Vierendeel, composto por quadros retangulares ou quadrados com conexões totalmente rígidas."
        es: "Pórtico de vigas Vierendeel, compuesto por marcos rectangulares o cuadrados con conexiones totalmente rígidas."
        en: "-2146826242"
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcColumn : IfcBeam ]"

    - Classe: Aço.Pórtico.Alma.Cheia
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Estrutura
        Niv3: Estrutura.Aço
        Niv4: Aço.Pórticos
      Definição:
        pt: "Pórtico de alma cheia para galpões e grandes vãos."
        es: "Pórtico de núcleo completo para almacenes y grandes aberturas."
        en: "Full-core portico for warehouses and large openings."
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcColumn : IfcBeam ]"

    - Classe: Aço.Treliça.Plana.Cobertura
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Estrutura
        Niv3: Estrutura.Aço
        Niv4: Aço.Treliças
      Definição:
        pt: "Treliça plana de cobertura de aço."
        es: "Cercha plana de acero para techo."
        en: "-2146826242"
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcColumn : IfcBeam ]"

    - Classe: Aço.Treliça.Plana.Suporte
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Estrutura
        Niv3: Estrutura.Aço
        Niv4: Aço.Treliças
      Definição:
        pt: "Treliça plana de suporte de aço."
        es: "-2146826242"
        en: "Flat steel support truss."
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcColumn : IfcBeam ]"

    - Classe: Aço.Treliça.Plana.Ponte
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Estrutura
        Niv3: Estrutura.Aço
        Niv4: Aço.Treliças
      Definição:
        pt: "Treliça plana de ponte de aço."
        es: "-2146826242"
        en: "Flat steel bridge truss."
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcColumn : IfcBeam ]"

    - Classe: Aço.Treliça.Espacial.Cobertura
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Estrutura
        Niv3: Estrutura.Aço
        Niv4: Aço.Treliças
      Definição:
        pt: "Treliça espacial de cobertura de aço."
        es: "-2146826242"
        en: "-2146826242"
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcColumn : IfcBeam ]"

    - Classe: Aço.Treliça.Espacial.Suporte
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Estrutura
        Niv3: Estrutura.Aço
        Niv4: Aço.Treliças
      Definição:
        pt: "Treliça espacial de suporte de aço."
        es: "Estructura de soporte de acero."
        en: "-2146826242"
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcColumn : IfcBeam ]"

    - Classe: Aço.Treliça.Espacial.Ponte
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Estrutura
        Niv3: Estrutura.Aço
        Niv4: Aço.Treliças
      Definição:
        pt: "Treliça espacial de ponte de aço."
        es: "Armadura espacial de puente de acero."
        en: "Steel bridge space truss."
      Elementos:
        categoria.revit: "[ OST_StructuralTruss ]"
        classe.ifc: "[ IfcColumn : IfcBeam ]"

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
        nome: Projeto_A
        classe: Projeto
        Fatos:
          descrição: "Projeto estrutural de aço"

    - Indivíduo:
        nome: Aço.da.Estrutura
        classe: De.Construção
        Fatos:
          é.classe.de.aço: "A572-50"
          descrição: "Aço utilizado na estrutura do projeto"

    - Indivíduo:
        nome: Aço.da.Fachada
        classe: De.Construção
        Fatos:
          é.classe.de.aço: "A242"
          descrição: "Aço utilizado na fachada do projeto"

    - Indivíduo:
        nome: Corten-A
        classe: Aço.Estrutural
        Fatos:
          SameAs: "A588-A"
          limite.de.escoamento: "345"
          limite.de.resistência: "485"
          descrição: "Liga de aço de alta resistência composto por carbono, cobre, crómo, níquel, fósforo, enxofre, manganês, silício e vanádio. É um aço que cria uma pátina de ferrugem estável e resiste à corrosão atmosférica"
          categoria.revit: "[ OST_Material ]"
          classe.ifc: "[ IfcMaterial ]"
          código.abnt: "[ 0M.20.20.01.01 ]"

    - Indivíduo:
        nome: A588-A
        classe: Aço.Estrutural
        Fatos:
          SameAs: "Corten-A"
          limite.de.escoamento: "345"
          limite.de.resistência: "485"
          descrição: "Liga de aço de alta resistência composto por carbono, cobre, crómo, níquel, fósforo, enxofre, manganês, silício e vanádio. É um aço que cria uma pátina de ferrugem estável e resiste à corrosão atmosférica"
          categoria.revit: "[ OST_Material ]"
          classe.ifc: "[ IfcMaterial ]"
          código.abnt: "[ 0M.20.20.01.01 ]"

    - Indivíduo:
        nome: A242
        classe: Aço.Estrutural
        Fatos:
          SameAs: "Corten-A"
          limite.de.escoamento: "345"
          limite.de.resistência: "480"
          descrição: "Liga de aço de alta resistência composto por carbono, cobre, crómo, níquel, fósforo, enxofre, manganês, silício e vanádio. É um aço que cria uma pátina de ferrugem estável e resiste à corrosão atmosférica"
          usado.em: "Em aplicação arquitetônica não estrutural como revestimentos de fachada, por exemplo."
          categoria.revit: "[ OST_Material ]"
          classe.ifc: "[ IfcMaterial ]"
          código.abnt: "[ 0M.20.20.01.01 ]"

    - Indivíduo:
        nome: A36
        classe: Aço.Estrutural
        Fatos:
          limite.de.escoamento: "250"
          limite.de.resistência: "400"
          descrição: "Liga de aço carbono de baixa liga"
          categoria.revit: "[ OST_Material ]"
          classe.ifc: "[ IfcMaterial ]"
          código.abnt: "[ 0M.20.20.01.01 ]"

    - Indivíduo:
        nome: A572-50
        classe: Aço.Estrutural
        Fatos:
          limite.de.escoamento: "345"
          limite.de.resistência: "450"
          descrição: "Liga de aço estrutural de alta resistência e baixa liga"
          categoria.revit: "[ OST_Material ]"
          classe.ifc: "[ IfcMaterial ]"
          código.abnt: "[ 0M.20.20.01.01 ]"

    - Indivíduo:
        nome: A572-60
        classe: Aço.Estrutural
        Fatos:
          limite.de.escoamento: "415"
          limite.de.resistência: "520"
          descrição: "Liga de aço estrutural de alta resistência e baixa liga"
          categoria.revit: "[ OST_Material ]"
          classe.ifc: "[ IfcMaterial ]"
          código.abnt: "[ 0M.20.20.01.01 ]"

    - Indivíduo:
        nome: WS350-Gerdau
        classe: Aço.Estrutural
        Fatos:
          limite.de.escoamento: "350"
          limite.de.resistência: "500"
          descrição: "Liga de aço patinável resistente à intempérie produzida pela Gerdau. Cumpre índice de corrosión ASTM G101 (6.3.1) ≥ 6,0"
          descrição: "Usar elementos de ligação de alta resistência, como parafusos, porcas e arruelas que cumpram à composição química prescrita em ASTM A325, Tipo 3, Grau A ou equivalente."
          categoria.revit: "[ OST_Material ]"
          classe.ifc: "[ IfcMaterial ]"
          código.abnt: "[ 0M.20.20.01.01 ]"

    - Indivíduo:
        nome: Alumínio_6060
        classe: Alumínio.Estrutural
        Fatos:
          descrição: "Liga de alumínio com média resistência mecânica, alta resistência à corrosão e excelente acabamento para anodização ou pintura eletrostática"
          categoria.revit: "[ OST_Material ]"
          classe.ifc: "[ IfcMaterial ]"
          código.abnt: "[ 0M.20.20.03 ]"

    - Indivíduo:
        nome: Alumínio_7075
        classe: Alumínio.Estrutural
        Fatos:
          descrição: "Liga de alumínio de alta resistência mecânica com teores maiores de de zinco e magnésio"
          categoria.revit: "[ OST_Material ]"
          classe.ifc: "[ IfcMaterial ]"
          código.abnt: "[ 0M.20.20.03 ]"

    - Indivíduo:
        nome: HP150x22
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP150x22"
          altura: "152"
          largura: "139"
          t.w: "5.8"
          t.f: "6.6"
          raio: "4.1"
          massa.linear: "22.5"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP150x29
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP150x29"
          altura: "157"
          largura: "138"
          t.w: "6.6"
          t.f: "9.3"
          raio: "4.18"
          massa.linear: "29.8"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP150x37
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP150x37"
          altura: "162"
          largura: "139"
          t.w: "8.1"
          t.f: "11.6"
          raio: "4.22"
          massa.linear: "37.1"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP200x35
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP200x35"
          altura: "201"
          largura: "181"
          t.w: "6.2"
          t.f: "10.2"
          raio: "4.5"
          massa.linear: "35.9"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP200x41
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP200x41"
          altura: "205"
          largura: "181"
          t.w: "7.2"
          t.f: "11.8"
          raio: "4.53"
          massa.linear: "41.7"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP200x46
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP200x46"
          altura: "203"
          largura: "181"
          t.w: "7.2"
          t.f: "11"
          raio: "5.58"
          massa.linear: "46.1"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP200x52
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP200x52"
          altura: "206"
          largura: "181"
          t.w: "7.9"
          t.f: "12.6"
          raio: "5.61"
          massa.linear: "52"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP200x53
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP200x53"
          altura: "204"
          largura: "181"
          t.w: "11.3"
          t.f: "11.3"
          raio: "5.57"
          massa.linear: "53"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP200x59
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP200x59"
          altura: "210"
          largura: "182"
          t.w: "9.1"
          t.f: "14.2"
          raio: "5.64"
          massa.linear: "59"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP200x71
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP200x71"
          altura: "216"
          largura: "181"
          t.w: "10.2"
          t.f: "17.4"
          raio: "5.7"
          massa.linear: "71"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP200x86
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP200x86"
          altura: "222"
          largura: "181"
          t.w: "13"
          t.f: "20.6"
          raio: "5.77"
          massa.linear: "86"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP250x62
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP250x62"
          altura: "246"
          largura: "225"
          t.w: "10.5"
          t.f: "10.7"
          raio: "6.89"
          massa.linear: "62"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP250x73
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP250x73"
          altura: "253"
          largura: "225"
          t.w: "8.6"
          t.f: "14.2"
          raio: "7.01"
          massa.linear: "73"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP250x80
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP250x80"
          altura: "256"
          largura: "225"
          t.w: "9.4"
          t.f: "15.6"
          raio: "7.04"
          massa.linear: "80"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP250x85
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP250x85"
          altura: "254"
          largura: "225"
          t.w: "14.4"
          t.f: "14.4"
          raio: "7"
          massa.linear: "85"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP250x89
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP250x89"
          altura: "260"
          largura: "225"
          t.w: "10.7"
          t.f: "17.3"
          raio: "7.06"
          massa.linear: "89"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP250x101
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP250x101"
          altura: "264"
          largura: "225"
          t.w: "11.9"
          t.f: "19.6"
          raio: "7.1"
          massa.linear: "101"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP250x115
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP250x115"
          altura: "269"
          largura: "225"
          t.w: "13.5"
          t.f: "22.1"
          raio: "7.16"
          massa.linear: "115"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP310x79
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP310x79"
          altura: "299"
          largura: "277"
          t.w: "11"
          t.f: "11"
          raio: "8.2"
          massa.linear: "79"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP310x93
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP310x93"
          altura: "303"
          largura: "277"
          t.w: "13.1"
          t.f: "13.1"
          raio: "8.26"
          massa.linear: "93"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP310x97
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP310x97"
          altura: "308"
          largura: "277"
          t.w: "9.9"
          t.f: "15.4"
          raio: "8.38"
          massa.linear: "97"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP310x107
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP310x107"
          altura: "311"
          largura: "277"
          t.w: "10.9"
          t.f: "17"
          raio: "8.41"
          massa.linear: "107"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP310x110
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP310x110"
          altura: "308"
          largura: "277"
          t.w: "15.4"
          t.f: "15.5"
          raio: "8.33"
          massa.linear: "110"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP310x117
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP310x117"
          altura: "314"
          largura: "277"
          t.w: "11.9"
          t.f: "18.7"
          raio: "8.44"
          massa.linear: "117"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP310x125
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP310x125"
          altura: "312"
          largura: "277"
          t.w: "17.4"
          t.f: "17.4"
          raio: "8.38"
          massa.linear: "125"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP360x91
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP360x91"
          altura: "353"
          largura: "320"
          t.w: "9.5"
          t.f: "16.4"
          raio: "6.9"
          massa.linear: "91"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP360x101
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP360x101"
          altura: "357"
          largura: "320"
          t.w: "10.5"
          t.f: "18.3"
          raio: "6.93"
          massa.linear: "101"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP360x110
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP360x110"
          altura: "360"
          largura: "320"
          t.w: "11.4"
          t.f: "19.9"
          raio: "6.96"
          massa.linear: "110"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: HP360x122
        classe: Perfil.Laminado.HP
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "HP360x122"
          altura: "363"
          largura: "320"
          t.w: "13"
          t.f: "21.7"
          raio: "6.98"
          massa.linear: "122"
          descrição: "Perfil estrutural de aço HP de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralColumns ]"
          classe.ifc: "[ IfcColumn ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W150x13
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W150x13"
          altura: "148"
          largura: "100"
          t.w: "4.32"
          t.f: "4.95"
          raio: "6.35"
          massa.linear: "13"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W150x18
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W150x18"
          altura: "153"
          largura: "102"
          t.w: "5.84"
          t.f: "7.11"
          raio: "6.39"
          massa.linear: "18"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W150x22
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W150x22"
          altura: "152"
          largura: "152"
          t.w: "5.84"
          t.f: "6.6"
          raio: "6.4"
          massa.linear: "22"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W150x24
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W150x24"
          altura: "160"
          largura: "102"
          t.w: "6.6"
          t.f: "10.3"
          raio: "6.3"
          massa.linear: "24"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W150x29
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W150x29"
          altura: "157"
          largura: "153"
          t.w: "6.6"
          t.f: "9.27"
          raio: "6.33"
          massa.linear: "29"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W150x37
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W150x37"
          altura: "162"
          largura: "154"
          t.w: "8.13"
          t.f: "11.6"
          raio: "6.3"
          massa.linear: "37"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W200x100
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W200x100"
          altura: "229"
          largura: "210"
          t.w: "14.5"
          t.f: "23.7"
          raio: "10.1"
          massa.linear: "100"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W200x15
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W200x15"
          altura: "200"
          largura: "100"
          t.w: "4.32"
          t.f: "5.21"
          raio: "7.59"
          massa.linear: "15"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W200x19
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W200x19"
          altura: "203"
          largura: "102"
          t.w: "5.84"
          t.f: "6.48"
          raio: "7.62"
          massa.linear: "19"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W200x22
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W200x22"
          altura: "206"
          largura: "102"
          t.w: "6.22"
          t.f: "8"
          raio: "7.6"
          massa.linear: "22"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W200x26
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W200x26"
          altura: "207"
          largura: "133"
          t.w: "5.84"
          t.f: "8.38"
          raio: "7.62"
          massa.linear: "26"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W200x31
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W200x31"
          altura: "210"
          largura: "134"
          t.w: "6.35"
          t.f: "10.2"
          raio: "7.6"
          massa.linear: "31"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W200x35
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W200x35"
          altura: "201"
          largura: "165"
          t.w: "6.22"
          t.f: "10.2"
          raio: "10"
          massa.linear: "35"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W200x41
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W200x41"
          altura: "205"
          largura: "166"
          t.w: "7.24"
          t.f: "11.8"
          raio: "10"
          massa.linear: "41"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W200x46
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W200x46"
          altura: "203"
          largura: "203"
          t.w: "7.24"
          t.f: "11"
          raio: "10.1"
          massa.linear: "46"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W200x52
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W200x52"
          altura: "206"
          largura: "204"
          t.w: "7.87"
          t.f: "12.6"
          raio: "10"
          massa.linear: "52"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W200x59
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W200x59"
          altura: "210"
          largura: "205"
          t.w: "9.14"
          t.f: "14.2"
          raio: "10"
          massa.linear: "59"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W200x71
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W200x71"
          altura: "216"
          largura: "206"
          t.w: "10.2"
          t.f: "17.4"
          raio: "10"
          massa.linear: "71"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W200x86
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W200x86"
          altura: "222"
          largura: "209"
          t.w: "13"
          t.f: "20.6"
          raio: "9.9"
          massa.linear: "86"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W250x101
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W250x101"
          altura: "264"
          largura: "257"
          t.w: "11.9"
          t.f: "19.6"
          raio: "12.7"
          massa.linear: "101"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W250x115
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W250x115"
          altura: "269"
          largura: "259"
          t.w: "13.5"
          t.f: "22.1"
          raio: "12.7"
          massa.linear: "115"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W250x131
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W250x131"
          altura: "275"
          largura: "261"
          t.w: "15.4"
          t.f: "25.1"
          raio: "12.7"
          massa.linear: "131"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W250x149
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W250x149"
          altura: "282"
          largura: "263"
          t.w: "17.3"
          t.f: "28.4"
          raio: "12.7"
          massa.linear: "149"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W250x167
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W250x167"
          altura: "289"
          largura: "265"
          t.w: "19.2"
          t.f: "31.8"
          raio: "12.7"
          massa.linear: "167"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W250x17
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W250x17"
          altura: "251"
          largura: "101"
          t.w: "4.83"
          t.f: "5.33"
          raio: "7.67"
          massa.linear: "17"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W250x22
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W250x22"
          altura: "254"
          largura: "102"
          t.w: "5.84"
          t.f: "6.86"
          raio: "7.64"
          massa.linear: "22"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W250x25
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W250x25"
          altura: "257"
          largura: "102"
          t.w: "6.1"
          t.f: "8.38"
          raio: "7.62"
          massa.linear: "25"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W250x28
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W250x28"
          altura: "260"
          largura: "102"
          t.w: "6.35"
          t.f: "10"
          raio: "7.7"
          massa.linear: "28"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W250x32
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W250x32"
          altura: "258"
          largura: "146"
          t.w: "6.1"
          t.f: "9.14"
          raio: "7.66"
          massa.linear: "32"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W250x38
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W250x38"
          altura: "262"
          largura: "147"
          t.w: "6.6"
          t.f: "11.2"
          raio: "7.6"
          massa.linear: "38"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W250x44
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W250x44"
          altura: "266"
          largura: "148"
          t.w: "7.62"
          t.f: "13"
          raio: "7.6"
          massa.linear: "44"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W250x73
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W250x73"
          altura: "253"
          largura: "254"
          t.w: "8.64"
          t.f: "14.2"
          raio: "12.7"
          massa.linear: "73"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W250x80
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W250x80"
          altura: "256"
          largura: "255"
          t.w: "9.4"
          t.f: "15.6"
          raio: "12.8"
          massa.linear: "80"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W250x89
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W250x89"
          altura: "260"
          largura: "256"
          t.w: "10.7"
          t.f: "17.3"
          raio: "12.7"
          massa.linear: "89"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W310x107
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W310x107"
          altura: "311"
          largura: "306"
          t.w: "10.9"
          t.f: "17"
          raio: "15.3"
          massa.linear: "107"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W310x117
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W310x117"
          altura: "314"
          largura: "307"
          t.w: "11.9"
          t.f: "18.7"
          raio: "15.1"
          massa.linear: "117"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W310x129
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W310x129"
          altura: "318"
          largura: "308"
          t.w: "13.1"
          t.f: "20.6"
          raio: "15.2"
          massa.linear: "129"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W310x143
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W310x143"
          altura: "323"
          largura: "309"
          t.w: "14"
          t.f: "22.9"
          raio: "15.2"
          massa.linear: "143"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W310x158
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W310x158"
          altura: "327"
          largura: "310"
          t.w: "15.5"
          t.f: "25.1"
          raio: "15.3"
          massa.linear: "158"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W310x179
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W310x179"
          altura: "333"
          largura: "313"
          t.w: "18"
          t.f: "28.2"
          raio: "15"
          massa.linear: "179"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W310x202
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W310x202"
          altura: "341"
          largura: "315"
          t.w: "20.1"
          t.f: "31.8"
          raio: "15.2"
          massa.linear: "202"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W310x21
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W310x21"
          altura: "303"
          largura: "101"
          t.w: "5.08"
          t.f: "5.72"
          raio: "7.58"
          massa.linear: "21"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W310x23
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W310x23"
          altura: "305"
          largura: "101"
          t.w: "5.59"
          t.f: "6.73"
          raio: "7.67"
          massa.linear: "23"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W310x28
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W310x28"
          altura: "309"
          largura: "102"
          t.w: "5.97"
          t.f: "8.89"
          raio: "7.61"
          massa.linear: "28"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W310x32
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W310x32"
          altura: "313"
          largura: "102"
          t.w: "6.6"
          t.f: "10.8"
          raio: "7.6"
          massa.linear: "32"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W310x38
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W310x38"
          altura: "310"
          largura: "165"
          t.w: "5.84"
          t.f: "9.65"
          raio: "7.65"
          massa.linear: "38"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W310x44
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W310x44"
          altura: "313"
          largura: "166"
          t.w: "6.6"
          t.f: "11.2"
          raio: "7.6"
          massa.linear: "44"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W310x52
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W310x52"
          altura: "317"
          largura: "167"
          t.w: "7.62"
          t.f: "13.2"
          raio: "7.6"
          massa.linear: "52"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W310x60
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W310x60*"
          altura: "303"
          largura: "203"
          t.w: "7.5"
          t.f: "13.1"
          raio: "6.35"
          massa.linear: "60"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W310x67
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W310x67*"
          altura: "306"
          largura: "204"
          t.w: "8.5"
          t.f: "14.6"
          raio: "6.35"
          massa.linear: "67"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W310x74
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W310x74*"
          altura: "310"
          largura: "205"
          t.w: "9.4"
          t.f: "16.3"
          raio: "6.35"
          massa.linear: "74"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W310x97
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W310x97"
          altura: "308"
          largura: "305"
          t.w: "9.91"
          t.f: "15.4"
          raio: "15.1"
          massa.linear: "97"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W360x101
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W360x101"
          altura: "357"
          largura: "255"
          t.w: "10.5"
          t.f: "18.3"
          raio: "15"
          massa.linear: "101"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W360x110
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W360x110"
          altura: "360"
          largura: "256"
          t.w: "11.4"
          t.f: "19.9"
          raio: "15.2"
          massa.linear: "110"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W360x122
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W360x122"
          altura: "363"
          largura: "257"
          t.w: "13"
          t.f: "21.7"
          raio: "15.1"
          massa.linear: "122"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W360x32
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W360x32"
          altura: "349"
          largura: "127"
          t.w: "5.84"
          t.f: "8.51"
          raio: "10.19"
          massa.linear: "32"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W360x39
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W360x39"
          altura: "353"
          largura: "128"
          t.w: "6.48"
          t.f: "10.7"
          raio: "10.1"
          massa.linear: "39"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W360x44
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W360x44"
          altura: "352"
          largura: "171"
          t.w: "6.86"
          t.f: "9.78"
          raio: "10.12"
          massa.linear: "44"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W360x51
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W360x51"
          altura: "355"
          largura: "171"
          t.w: "7.24"
          t.f: "11.6"
          raio: "10.1"
          massa.linear: "51"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W360x57
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W360x57"
          altura: "358"
          largura: "172"
          t.w: "7.87"
          t.f: "13.1"
          raio: "10.1"
          massa.linear: "57"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W360x64
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W360x64"
          altura: "347"
          largura: "203"
          t.w: "7.75"
          t.f: "13.5"
          raio: "14.9"
          massa.linear: "64"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W360x72
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W360x72"
          altura: "350"
          largura: "204"
          t.w: "8.64"
          t.f: "15.1"
          raio: "15.1"
          massa.linear: "72"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W360x79
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W360x79"
          altura: "354"
          largura: "205"
          t.w: "9.4"
          t.f: "16.8"
          raio: "15"
          massa.linear: "79"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W360x91
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W360x91"
          altura: "353"
          largura: "254"
          t.w: "9.53"
          t.f: "16.4"
          raio: "15.1"
          massa.linear: "91"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W410x38
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W410x38"
          altura: "399"
          largura: "140"
          t.w: "6.35"
          t.f: "8.76"
          raio: "10.24"
          massa.linear: "38"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W410x46
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W410x46"
          altura: "403"
          largura: "140"
          t.w: "6.99"
          t.f: "11.2"
          raio: "10.2"
          massa.linear: "46"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W410x53
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W410x53"
          altura: "403"
          largura: "177"
          t.w: "7.49"
          t.f: "10.9"
          raio: "10.2"
          massa.linear: "53"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W410x60
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W410x60"
          altura: "407"
          largura: "178"
          t.w: "7.75"
          t.f: "12.8"
          raio: "10.2"
          massa.linear: "60"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W410x67
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W410x67"
          altura: "410"
          largura: "179"
          t.w: "8.76"
          t.f: "14.4"
          raio: "10.2"
          massa.linear: "67"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W410x75
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W410x75"
          altura: "413"
          largura: "180"
          t.w: "9.65"
          t.f: "16"
          raio: "10.2"
          massa.linear: "75"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W410x85
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W410x85"
          altura: "417"
          largura: "181"
          t.w: "10.9"
          t.f: "18.2"
          raio: "10.2"
          massa.linear: "85"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W460x106
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W460x106"
          altura: "469"
          largura: "194"
          t.w: "12.6"
          t.f: "20.6"
          raio: "10.1"
          massa.linear: "106"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W460x52
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W460x52"
          altura: "450"
          largura: "152"
          t.w: "7.62"
          t.f: "10.8"
          raio: "10.2"
          massa.linear: "52"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W460x60
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W460x60"
          altura: "455"
          largura: "153"
          t.w: "8"
          t.f: "13.3"
          raio: "10.2"
          massa.linear: "60"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W460x68
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W460x68"
          altura: "459"
          largura: "154"
          t.w: "9.14"
          t.f: "15.4"
          raio: "10.3"
          massa.linear: "68"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W460x74
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W460x74"
          altura: "457"
          largura: "190"
          t.w: "9.02"
          t.f: "14.5"
          raio: "10.2"
          massa.linear: "74"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W460x82
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W460x82"
          altura: "460"
          largura: "191"
          t.w: "9.91"
          t.f: "16"
          raio: "10.2"
          massa.linear: "82"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W460x89
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W460x89"
          altura: "463"
          largura: "192"
          t.w: "10.5"
          t.f: "17.7"
          raio: "10.2"
          massa.linear: "89"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W460x97
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W460x97"
          altura: "466"
          largura: "193"
          t.w: "11.4"
          t.f: "19.1"
          raio: "10.1"
          massa.linear: "97"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W530x101
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W530x101"
          altura: "537"
          largura: "210"
          t.w: "10.9"
          t.f: "17.4"
          raio: "12.8"
          massa.linear: "101"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W530x109
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W530x109"
          altura: "539"
          largura: "211"
          t.w: "11.6"
          t.f: "18.8"
          raio: "12.7"
          massa.linear: "109"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W530x123
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W530x123"
          altura: "544"
          largura: "212"
          t.w: "13.1"
          t.f: "21.2"
          raio: "12.8"
          massa.linear: "123"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W530x138
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W530x138"
          altura: "549"
          largura: "214"
          t.w: "14.7"
          t.f: "23.6"
          raio: "12.7"
          massa.linear: "138"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W530x66
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W530x66"
          altura: "525"
          largura: "165"
          t.w: "8.89"
          t.f: "11.4"
          raio: "12.7"
          massa.linear: "66"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W530x72
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W530x72"
          altura: "524"
          largura: "207"
          t.w: "8.89"
          t.f: "10.9"
          raio: "12.7"
          massa.linear: "72"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W530x74
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W530x74"
          altura: "529"
          largura: "166"
          t.w: "9.65"
          t.f: "13.6"
          raio: "12.8"
          massa.linear: "74"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W530x82
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W530x82"
          altura: "528"
          largura: "209"
          t.w: "9.53"
          t.f: "13.3"
          raio: "12.6"
          massa.linear: "82"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W530x85
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W530x85"
          altura: "535"
          largura: "166"
          t.w: "10.3"
          t.f: "16.5"
          raio: "12.7"
          massa.linear: "85"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W530x92
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W530x92"
          altura: "533"
          largura: "209"
          t.w: "10.2"
          t.f: "15.6"
          raio: "12.8"
          massa.linear: "92"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W610x101
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W610x101"
          altura: "603"
          largura: "228"
          t.w: "10.5"
          t.f: "14.9"
          raio: "12.8"
          massa.linear: "101"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W610x113
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W610x113"
          altura: "608"
          largura: "228"
          t.w: "11.2"
          t.f: "17.3"
          raio: "12.7"
          massa.linear: "113"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W610x125
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W610x125"
          altura: "612"
          largura: "229"
          t.w: "11.9"
          t.f: "19.6"
          raio: "12.7"
          massa.linear: "125"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W610x140
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W610x140"
          altura: "617"
          largura: "230"
          t.w: "13.1"
          t.f: "22.2"
          raio: "12.9"
          massa.linear: "140"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W610x153
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W610x153"
          altura: "623"
          largura: "229"
          t.w: "14"
          t.f: "24.9"
          raio: "12.7"
          massa.linear: "153"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W610x155
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W610x155"
          altura: "611"
          largura: "324"
          t.w: "12.7"
          t.f: "19.1"
          raio: "12.7"
          massa.linear: "155"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W610x174
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W610x174"
          altura: "616"
          largura: "325"
          t.w: "14"
          t.f: "21.6"
          raio: "12.7"
          massa.linear: "174"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W610x195
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W610x195"
          altura: "622"
          largura: "328"
          t.w: "15.4"
          t.f: "24.4"
          raio: "12.7"
          massa.linear: "195"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W610x82
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W610x82"
          altura: "599"
          largura: "178"
          t.w: "10"
          t.f: "12.8"
          raio: "12.9"
          massa.linear: "82"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W610x92
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W610x92"
          altura: "603"
          largura: "179"
          t.w: "10.9"
          t.f: "15"
          raio: "12.7"
          massa.linear: "92"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: W610x217
        classe: Perfil.Laminado.W
        Fatos:
          é.classe.de.aço: "A572-50"
          bitola: "W610x217"
          altura: "627"
          largura: "328"
          t.w: "16.5"
          t.f: "27.7"
          raio: "12.7"
          massa.linear: "217"
          descrição: "Perfil estrutural de aço W de abas paralelas iguais"
          quem.fabricou: "Gerdau"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: Parafuso_01
        classe: Parafuso.ASTM
        Fatos:
          nome: "ASTM A325"
          descrição: "Parafuso estrutural de alta resistência ASTM A325"
          categoria.revit: "[ OST_StructConnectionBolts ]"
          classe.ifc: "[ IfcStructuralConnection ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: Parafuso_02
        classe: Parafuso.ASTM
        Fatos:
          nome: "ASTM A307B"
          descrição: "Parafuso estrutural resistente a oxidação ASTM A307B"
          categoria.revit: "[ OST_StructConnectionBolts ]"
          classe.ifc: "[ IfcStructuralConnection ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: Parafuso_03
        classe: Parafuso.ASTM
        Fatos:
          nome: "ASTM A394TO"
          descrição: "Parafuso estrutural de alta resistência ASTM A394TO"
          categoria.revit: "[ OST_StructConnectionBolts ]"
          classe.ifc: "[ IfcStructuralConnection ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: Parafuso_04
        classe: Parafuso.ASTM
        Fatos:
          nome: "ASTM A490"
          descrição: "Parafuso estrutural de alta resistência ASTM A490"
          categoria.revit: "[ OST_StructConnectionBolts ]"
          classe.ifc: "[ IfcStructuralConnection ]"
          código.abnt: "[ 3E ]"

    - Indivíduo:
        nome: Estrutura.Principal
        classe: Estrutura.Aço
        Fatos:
          é.pertencente.a: "Projeto_A"
          descrição: "Aço utilizado na estrutura principal do projeto"

    - Indivíduo:
        nome: Estrutura.Secundária
        classe: Estrutura.Aço
        Fatos:
          é.pertencente.a: "Projeto_A"
          descrição: "Aço utilizado na estrutura secundária do projeto"

    - Indivíduo:
        nome: Estrutura.de.Apoio
        classe: Estrutura.Aço
        Fatos:
          é.pertencente.a: "Projeto_A"
          descrição: "Aço utilizado nas estruturas de apoio do projeto"

    - Indivíduo:
        nome: VP.01
        classe: Aço.Viga.Perimetral
        Fatos:
          é.membro.de: "Estrutura.Principal"
          é.membro.de: "Estrutura.de.Apoio"
          é.bitola: "W150x13"
          descrição: "Viga perimetral da fachada"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E.12.06.02 ]"

    - Indivíduo:
        nome: VP.02
        classe: Aço.Viga.Perimetral
        Fatos:
          é.membro.de: "Estrutura.Principal"
          é.membro.de: "Estrutura.de.Apoio"
          é.bitola: "W150x13"
          descrição: "Viga perimetral da fachada"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E.12.06.02 ]"

    - Indivíduo:
        nome: VP.03
        classe: Aço.Viga.Perimetral
        Fatos:
          é.membro.de: "Estrutura.Principal"
          é.membro.de: "Estrutura.de.Apoio"
          é.bitola: "W150x18"
          descrição: "Viga perimetral da fachada"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E.12.06.02 ]"

    - Indivíduo:
        nome: VP.04
        classe: Aço.Viga.Perimetral
        Fatos:
          é.membro.de: "Estrutura.Principal"
          é.membro.de: "Estrutura.de.Apoio"
          é.bitola: "W150x18"
          descrição: "Viga perimetral da fachada"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E.12.06.02 ]"

    - Indivíduo:
        nome: VI.01
        classe: Aço.Viga.Interna
        Fatos:
          é.membro.de: "Estrutura.Principal"
          é.membro.de: "Estrutura.de.Apoio"
          é.bitola: "W150x18"
          descrição: "Viga interior"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E.12.06.02 ]"

    - Indivíduo:
        nome: VI.02
        classe: Aço.Viga.Interna
        Fatos:
          é.membro.de: "Estrutura.Principal"
          é.membro.de: "Estrutura.de.Apoio"
          é.bitola: "W150x18"
          descrição: "Viga interior"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E.12.06.02 ]"

    - Indivíduo:
        nome: VI.03
        classe: Aço.Viga.Interna
        Fatos:
          é.membro.de: "Estrutura.Principal"
          é.membro.de: "Estrutura.de.Apoio"
          é.bitola: "W150x22"
          descrição: "Viga interior"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E.12.06.02 ]"

    - Indivíduo:
        nome: VI.04
        classe: Aço.Viga.Interna
        Fatos:
          é.membro.de: "Estrutura.Principal"
          é.membro.de: "Estrutura.de.Apoio"
          é.bitola: "W150x22"
          descrição: "Viga interior"
          categoria.revit: "[ OST_StructuralFraming ]"
          classe.ifc: "[ IfcBeam ]"
          código.abnt: "[ 3E.12.06.02 ]"

---
