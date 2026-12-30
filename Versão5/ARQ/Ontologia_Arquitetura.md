---
type: Arquitetura
título: Arquivo de consulta do tema Arquitetura
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 30/12/2026 15:17:59
---
```yaml

Ontologia:
  Informação:
          DataHora: "30/12/2026 14:59:32"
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

    - Classe: 100.Piso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Estudos.de.Arquitetura
        Niv4: Preliminar
      Definição:
        pt: "Piso definido em etapas iniciais do projeto. Nivel de detalhamento, desenvolvimento ou informação 100."
        es: "Piso definido en las primeras etapas del proyecto. Nivel de detalle, desarrollo o información 100."
        en: "Floor defined in the early stages of the project. Level of detail, development or information 100."
      Elementos:
        categoria.revit: "[ OST_Floors ]"
        classe.ifc: "[ IfcSlab ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: 100.Parede
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Estudos.de.Arquitetura
        Niv4: Preliminar
      Definição:
        pt: "Paredes definida em etapas iniciais do projeto. Nivel de detalhamento, desenvolvimento ou informação 100."
        es: "Paredes definidas en las primeras etapas del proyecto. Nivel de detalle, desarrollo o información 100."
        en: "Walls defined in early stages of the project. Level of detail, development or information 100."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcCovering ]"
      Códigos:
        código.abnt: "[ 3E.16.04 ]"

    - Classe: 100.Divisória
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Estudos.de.Arquitetura
        Niv4: Preliminar
      Definição:
        pt: "Divisória definida em etapas iniciais do projeto. Nivel de detalhamento, desenvolvimento ou informação 100."
        es: "Tabique definido en las primeras etapas del proyecto. Nivel de detalle, desarrollo o información 100."
        en: "A partition defined in the early stages of the project. Level of detail, development or information 100."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcCovering ]"
      Códigos:
        código.abnt: "[ 3E.16.04 ]"

    - Classe: 100.Forro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Estudos.de.Arquitetura
        Niv4: Preliminar
      Definição:
        pt: "Forro definido em etapas iniciais do projeto. Nivel de detalhamento, desenvolvimento ou informação 100."
        es: "Cielorraso definido en las primeras etapas del proyecto. Nivel de detalle, desarrollo o información 100."
        en: "Ceiling defined in the early stages of the project. Level of detail, development or information 100."
      Elementos:
        categoria.revit: "[ OST_Ceilings ]"
        classe.ifc: "[ IfcCovering ]"
      Códigos:
        código.abnt: "[ 3E.16.04 ]"

    - Classe: 100.Porta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Estudos.de.Arquitetura
        Niv4: Preliminar
      Definição:
        pt: "Porta. Nivel de detalhamento, desenvolvimento ou informação 200."
        es: "Puerta. Nivel de detalle, desarrollo o información 100."
        en: "Door. Level of detail, development or information 200."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: 100.Janela
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Estudos.de.Arquitetura
        Niv4: Preliminar
      Definição:
        pt: "Janela. Nivel de detalhamento, desenvolvimento ou informação 200."
        es: "Ventana. Nivel de detalle, desarrollo o información 100."
        en: "Window. Level of detail, development or information 200."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"
      Códigos:
        código.abnt: "[ 3E.20.04.02 ]"

    - Classe: 200.Piso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Estudos.de.Arquitetura
        Niv4: AnteProjeto
      Definição:
        pt: "Piso definido em etapa de anteprojeto ou projeto básico. Nivel de detalhamento, desenvolvimento ou informação 200."
        es: "Piso definido en la etapa de diseño preliminar o diseño básico. Nivel de detalle, desarrollo o información 200."
        en: "Floor defined in the preliminary design or basic design stage. Level of detail, development or information 200."
      Elementos:
        categoria.revit: "[ OST_Floors ]"
        classe.ifc: "[ IfcSlab ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: 200.Parede
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Estudos.de.Arquitetura
        Niv4: AnteProjeto
      Definição:
        pt: "Paredes definida em etapa de anteprojeto ou projeto básico. Nivel de detalhamento, desenvolvimento ou informação 200."
        es: "Paredes definidas en la etapa de diseño preliminar o diseño básico. Nivel de detalle, desarrollo o información 200."
        en: "Walls defined in the preliminary design or basic design stage. Level of detail, development or information 200."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcCovering ]"
      Códigos:
        código.abnt: "[ 3E.16.04 ]"

    - Classe: 200.Divisória
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Estudos.de.Arquitetura
        Niv4: AnteProjeto
      Definição:
        pt: "Divisória definida em etapa de anteprojeto ou projeto básico. Nivel de detalhamento, desenvolvimento ou informação 200."
        es: "Tabique definido en la etapa de diseño preliminar o diseño básico. Nivel de detalle, desarrollo o información 200."
        en: "Partition defined in the preliminary design or basic design stage. Level of detail, development or information 200."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcCovering ]"
      Códigos:
        código.abnt: "[ 3E.16.04 ]"

    - Classe: 200.Forro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Estudos.de.Arquitetura
        Niv4: AnteProjeto
      Definição:
        pt: "Forro definido em etapa de anteprojeto ou projeto básico. Nivel de detalhamento, desenvolvimento ou informação 200."
        es: "Cielorraso definido en la etapa de diseño preliminar o diseño básico. Nivel de detalle, desarrollo o información 200."
        en: "Ceiling defined in the preliminary design or basic design stage. Level of detail, development or information 200."
      Elementos:
        categoria.revit: "[ OST_Ceilings ]"
        classe.ifc: "[ IfcCovering ]"
      Códigos:
        código.abnt: "[ 3E.16.04 ]"

    - Classe: 200.Porta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Estudos.de.Arquitetura
        Niv4: AnteProjeto
      Definição:
        pt: "Porta. Nivel de detalhamento, desenvolvimento ou informação 200."
        es: "Puerta. desarrollo o información 200."
        en: "Door. Level of detail, development or information 200."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: 200.Janela
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Estudos.de.Arquitetura
        Niv4: AnteProjeto
      Definição:
        pt: "Janela. Nivel de detalhamento, desenvolvimento ou informação 200."
        es: "Ventana. Nivel de detalle, desarrollo o información 200."
        en: "Window. Level of detail, development or information 200."
      Elementos:
        categoria.revit: "[ OST_Windows ]"
        classe.ifc: "[ IfcWindow ]"
      Códigos:
        código.abnt: "[ 3E.20.04.02 ]"

    - Classe: Bloco.Principal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Estudos.de.Arquitetura
        Niv4: Volumetrias
      Definição:
        pt: "É a massa volumétrica do bloco principal do projeto."
        es: "Es la masa volumétrica del bloque principal del proyecto."
        en: "It is the volumetric mass of the main block of the project."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Bloco.Secundário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Estudos.de.Arquitetura
        Niv4: Volumetrias
      Definição:
        pt: "É a massa volumétrica do bloco secundário do projeto."
        es: "Es la masa volumétrica del bloque secundario del proyecto."
        en: "It is the volumetric mass of the secondary block of the project."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Bloco.Excêntrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Estudos.de.Arquitetura
        Niv4: Volumetrias
      Definição:
        pt: "É a massa volumétrica de um bloco excêntrico do bloco principal do projeto."
        es: "Es la masa volumétrica de un bloque excéntrico del bloque principal del proyecto."
        en: "It is the volumetric mass of an eccentric block of the main block of the project."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Volume.Formal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Massas
        Niv4: Massas
      Definição:
        pt: "Massa: forma da massa."
        es: "Masa: forma de la masa."
        en: "Dough: shape of the dough."
      Elementos:
        categoria.revit: "[ OST_MassForm ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Volume.Massas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Massas
        Niv4: Massas
      Definição:
        pt: "Massa: massa."
        es: "Masa: masa."
        en: "Dough: dough."
      Elementos:
        categoria.revit: "[ OST_Massing ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massas.Zonas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Massas
        Niv4: Massas
      Definição:
        pt: "Massa: zonas."
        es: "Misa: zonas."
        en: "Mass: zones."
      Elementos:
        categoria.revit: "[ OST_MassZone ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massa.Void
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Massas
        Niv4: Massas
      Definição:
        pt: "Massa: massa de substração."
        es: "Masa: masa que resta."
        en: "Mass: mass of subtraction."
      Elementos:
        categoria.revit: "[ OST_MassCutter ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massa.Divisor.de.Face
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Massas
        Niv4: Massas
      Definição:
        pt: "Massa: divisor de faces."
        es: "Masa: separador de faces."
        en: "Mass: face divider."
      Elementos:
        categoria.revit: "[ OST_MassFaceSplitter ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massa.Contorno
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Massas
        Niv4: Massas
      Definição:
        pt: "Massa: contornos de corte."
        es: "Masa: corte de contornos."
        en: "Dough: cutting contours."
      Elementos:
        categoria.revit: "[ OST_MassingCutOutlines ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massa.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Massas
        Niv4: Massas
      Definição:
        pt: "Massa: contornos de corte."
        es: "Masa: corte de contornos."
        en: "Dough: cutting contours."
      Elementos:
        categoria.revit: "[ OST_MassingProjectionOutlines ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Plano.de.Laje
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: piso."
        es: "Masa: piso."
        en: "Dough: floor."
      Elementos:
        categoria.revit: "[ OST_MassFloor ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Planos.das.Lajes
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: todos os pisos."
        es: "Misa: todos los pisos."
        en: "Mass: all floors."
      Elementos:
        categoria.revit: "[ OST_MassFloorsAll ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Envoltória
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: parede externa."
        es: "Masa: pared externa."
        en: "Mass: external wall."
      Elementos:
        categoria.revit: "[ OST_MassExteriorWall ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Envoltória.Subsolos
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: parede externa subsolos."
        es: "Masa: pared exterior del subsuelo."
        en: "Mass: external wall basements."
      Elementos:
        categoria.revit: "[ OST_MassExteriorWallUnderground ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Fachada.Envidraçada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: envidraçado."
        es: "Masa: ventanas de vidrio."
        en: "Dough: glazed."
      Elementos:
        categoria.revit: "[ OST_MassGlazing ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Fachadas.Envidraçadas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: todos os envidraçados."
        es: "Masa: todss las ventanas de vidrio."
        en: "Mass: all glazing."
      Elementos:
        categoria.revit: "[ OST_MassGlazingAll ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massas.Paredes.Internas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: as paredes interiores."
        es: "Masa: paredes interiores."
        en: "Mass: the interior walls."
      Elementos:
        categoria.revit: "[ OST_MassInteriorWall ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massas.Paredes
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: todas as paredes."
        es: "Misa: todas las paredes."
        en: "Dough: all walls."
      Elementos:
        categoria.revit: "[ OST_MassWallsAll ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massas.Aberturas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: aberturas."
        es: "Masa: aberturas."
        en: "Dough: openings."
      Elementos:
        categoria.revit: "[ OST_MassOpening ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massas.Lajes
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: lajes."
        es: "Masa: losas."
        en: "Mass: slabs."
      Elementos:
        categoria.revit: "[ OST_MassSlab ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massas.Telhados
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: telhados."
        es: "Masa: techos."
        en: "Dough: roofs."
      Elementos:
        categoria.revit: "[ OST_MassRoof ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massas.Brises
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: brises."
        es: "Masa: para-soles."
        en: "Dough: brises."
      Elementos:
        categoria.revit: "[ OST_MassShade ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Massas.Claraboias
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Massas
        Niv4: Superfícies
      Definição:
        pt: "Massa: claraboias."
        es: "Masa: claraboyas."
        en: "Dough: skylights."
      Elementos:
        categoria.revit: "[ OST_MassSkylights ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Telhado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados
      Definição:
        pt: "Telhado."
        es: "Tejado."
        en: "Roof."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoof ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Telhado.Verde
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados
      Definição:
        pt: "Telhado ecológico com camadas drenantes e captadores de agua de chuva."
        es: "Tejado verde ecológico, con capa drenante e captación de aguas pluviales."
        en: "Ecological roof with drainage layers and rainwater catchers."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoof ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Telhado.Barril
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados
      Definição:
        pt: "Telhado ou teto com forma semicilíndrica."
        es: "Tejado con forma semicilíndrica."
        en: "Roof or ceiling with a semi-cylindrical shape."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofBARREL_ROOF ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Telhado.Borboleta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados
      Definição:
        pt: "Telhado com duas inclinações, cada uma descendo em direção aos beirais."
        es: "Tejado con dos vertientes, cada una de las cuales desciende hacia el alero."
        en: "Furniture with countertop and optional drawers for a single person."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofBUTTERFLY_ROOF ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Telhado.Cúpula
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados
      Definição:
        pt: "Telhado hemisférico."
        es: "Tejado semiesférica."
        en: "Hemispherical roof."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofDOME_ROOF ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Telhado.Plano
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados
      Definição:
        pt: "Telhado sem inclinação ou com apenas uma ligeira inclinação para drenar a água de chuva."
        es: "Tejado sin pendiente o con solo una ligera pendiente para drenar el agua de lluvia."
        en: "Roof without slope or with only a slight slope to drain rainwater."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofFLAT_ROOF ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Telhado.Livre
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados
      Definição:
        pt: "Telhado com forma livre."
        es: "Tejado con forma libre."
        en: "Roof in a free form."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofFREEFORM ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Telhado.Inclinado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados
      Definição:
        pt: "Telhado com uma única inclinação."
        es: "Tejado a una sola vertiente."
        en: "Roof with a single slope."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofSHED_ROOF ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Telhado.2.Aguas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados
      Definição:
        pt: "Telhado inclinado para baixo em duas partes a partir de uma cumeeira central, de modo a formar uma empena em cada extremidade."
        es: "Tejado que se inclina hacia abajo en dos partes desde una cumbrera central para formar un hastial en cada extremo."
        en: "Roof sloped downwards in two parts from a central ridge so as to form a gable at each end."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofGABLE_ROOF ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Telhado.4.Aguas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados
      Definição:
        pt: "Telhado com extremidades inclinadas e lados que se encontram numa projeção inclinada."
        es: "Tejado con extremos inclinados y lados que se unen en un saliente inclinado."
        en: "Roof with sloping ends and sides that meet in a sloping projection."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofHIP_ROOF ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Telhado.Agua.Furtada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados
      Definição:
        pt: "Telhado com uma extremidade de quatro águas truncando uma empena."
        es: "Tejado con un extremo a cuatro aguas que trunca un hastial."
        en: "Roof with a hipped end truncating a gable."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofHIPPED_GABLE_ROOF ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Telhado.Mansarda
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados
      Definição:
        pt: "Telhado com de cada lado parte inferior mais íngreme e parte superior mais rasa."
        es: "Tejado con fondo más empinado a cada lado y parte superior menos profunda."
        en: "Roof with steeper bottom on each side and shallower top."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofMANSARD_ROOF ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Telhado.Mansarda.Americana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados
      Definição:
        pt: "Telhado inclinado para baixo em duas partes a partir de uma cumeeira central, de modo a formar uma empena em cada extremidade."
        es: "Tejado se inclina hacia abajo en dos partes desde una cumbrera central para formar un hastial en cada extremo."
        en: "Roof sloped downwards in two parts from a central ridge so as to form a gable at each end."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofGAMBREL_ROOF ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Telhado.Pavilhão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados
      Definição:
        pt: "Telhado de quadril piramidal."
        es: "Tejado piramidal a cuatro aguas."
        en: "Pyramidal hip roof."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofPAVILION_ROOF ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Telhado.Arco.Iris
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados
      Definição:
        pt: "Telhado de duas águas em forma de amplo arco gótico, com superfícies convexas e levemente inclinadas."
        es: "Tejado a dos aguas en forma de amplio arco gótico, con superficies convexas y ligeramente inclinadas."
        en: "Gable roof in the shape of a wide Gothic arch, with convex and slightly sloping surfaces."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoofRAINBOW_ROOF ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Telhado.Abertura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados
      Definição:
        pt: "Telhados: aberturas."
        es: "Tejados y cubiertas:: aperturas."
        en: "Roofs: openings."
      Elementos:
        categoria.revit: "[ OST_RoofOpening ]"
        classe.ifc: "[ IfcRoof ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Telhado.Perímetro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados
      Definição:
        pt: "Telhados: arestas interiores."
        es: "Tejados y cubiertas: aristas interiores."
        en: "Roofs: interior edges."
      Elementos:
        categoria.revit: "[ OST_RoofsInteriorEdges ]"
        classe.ifc: "[ IfcRoof ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Beiral.Frente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados.Beirais
      Definição:
        pt: "Telhados: acabamento do beiral."
        es: "Alero del tejado: terminación."
        en: "Roofs: eaves finish."
      Elementos:
        categoria.revit: "[ OST_Fascia ]"
        classe.ifc: "[ IfcRoof ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Beiral.Forro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados.Beirais
      Definição:
        pt: "Telhados: forro interno do beiral."
        es: "Alero del tejado: cielorraso interno."
        en: "Roofs: inner lining of the eaves."
      Elementos:
        categoria.revit: "[ OST_RoofSoffit ]"
        classe.ifc: "[ IfcRoof ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Calha.Moldura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados.Calhas
      Definição:
        pt: "Telhados: calha de aguas pluviais do beiral tipo moldura."
        es: "Alero del tejado: canaleta de agua pluvial tipo moldura."
        en: "Roofs: frame-type eaves rainwater gutter."
      Elementos:
        categoria.revit: "[ OST_Gutter ]"
        classe.ifc: "[ IfcRoof ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Calha.Americana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados.Calhas
      Definição:
        pt: "Telhados: calha de aguas pluviais do beiral tipo americana."
        es: "Alero del tejado: canaleta de agua pluvial tipo americana."
        en: "Roofs: rainwater gutter of the American type eaves."
      Elementos:
        categoria.revit: "[ OST_Gutter ]"
        classe.ifc: "[ IfcRoof ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Calha.Quadrada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados.Calhas
      Definição:
        pt: "Telhados: calha de aguas pluviais do beiral tipo quadrada."
        es: "Alero del tejado: canaleta de agua pluvial tipo cuadrada."
        en: "Roofs: square type eaves rainwater gutter."
      Elementos:
        categoria.revit: "[ OST_Gutter ]"
        classe.ifc: "[ IfcRoof ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Calha.Rincão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados.Calhas
      Definição:
        pt: "Telhados: calha de aguas pluviais do telhado para o rincão."
        es: "Alero del tejado: canaleta de agua pluvial para el rincón."
        en: "Roofs: rainwater gutter from the roof to the corner."
      Elementos:
        categoria.revit: "[ OST_Gutter ]"
        classe.ifc: "[ IfcRoof ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Telhado.Projeção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados.Camadas
      Definição:
        pt: "Telhados: projeção."
        es: "Tejados y cubiertas: projeção."
        en: "Roofs: projection."
      Elementos:
        categoria.revit: "[ OST_RoofsProjection ]"
        classe.ifc: "[ IfcRoof ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Telhado.Núcleo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados.Camadas
      Definição:
        pt: "Telhados: núcleo."
        es: "Tejados y cubiertas: núcleo."
        en: "Roofs: core."
      Elementos:
        categoria.revit: "[ OST_RoofsStructure ]"
        classe.ifc: "[ IfcRoof ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Telhado.Substrato
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Coberturas
        Niv4: Telhados.Camadas
      Definição:
        pt: "Telhados: substrato."
        es: "Tejados y cubiertas: substrato."
        en: "Roofs: substrate."
      Elementos:
        categoria.revit: "[ OST_RoofsSubstrate ]"
        classe.ifc: "[ IfcRoof ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Drywall
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Divisórias.Fixas
      Definição:
        pt: "Divisória tipo DryWall."
        es: "Tabique tipo DryWall."
        en: "DryWall type partition."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Drywall.Acústico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Divisórias.Fixas
      Definição:
        pt: "Divisória tipo DryWall reforçada com chapas acústicas e isolamento de lá de vidro."
        es: "Tabique tipo DryWall reforzado con chapas acústicas y aislamiento com lana de vidro. "
        en: "DryWall partition reinforced with acoustic sheets and glass wool insulation."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Divisória.Vidro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Divisórias.Fixas
      Definição:
        pt: "Divisória de vidro."
        es: "Tabique de vidrio."
        en: "Glass partition."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Divisória.Gesso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Divisórias.Fixas
      Definição:
        pt: "Divisória de gesso."
        es: "Tabique de yeso."
        en: "Plaster partition."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Divisória.Naval
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Divisórias.Fixas
      Definição:
        pt: "Divisória leve tipo naval com placas de 1,20 x 2,10 m e espessura de 3,5 cm. "
        es: "Tabique leve tipo divisória naval de placas de 1,20 x 2,10 m y espesor de 3,5 cm. "
        en: "Light naval type partition with plates of 1.20 x 2.10 m and thickness of 3.5 cm."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Divisória.Laminada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Divisórias.Fixas
      Definição:
        pt: "Divisória de placas de laminado estrutural TS para boxes sanitários."
        es: "Tabique de placa de laminado estrutural TS para división de cabinas sanitarias."
        en: "TS structural laminate board partition for sanitary boxes."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Divisória.Pedra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Divisórias.Fixas
      Definição:
        pt: "Divisória de placas de granilite para boxes sanitários."
        es: "Tabique de placa de granilite para división de cabinas sanitarias."
        en: "Granilite plate divider for sanitary boxes."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Divisória.Acústica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Divisórias.Fixas
      Definição:
        pt: "Divisória montada fixa acústica"
        es: "Tabique acústico fijo montado"
        en: "Acoustic fixed mounted partition"
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Divisória.Cega
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Divisórias.Fixas
      Definição:
        pt: "Divisória montada fixa cega"
        es: "Tabique ciego fijo montado"
        en: "Blind fixed mounted partition"
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Divisória.Com.Visor
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Divisórias.Fixas
      Definição:
        pt: "Divisória montada fixa com visor"
        es: "Tabique fijo montado con vidrio"
        en: "Fixed mounted partition with display"
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Divisória.Deslizante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Divisórias.Articuladas
      Definição:
        pt: "Divisória montada articulada deslizante"
        es: "Tabique deslizante montado con bisagras"
        en: "Sliding hinged mounted partition"
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Divisória.Retratil
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Divisórias.Articuladas
      Definição:
        pt: "Divisória montada articulada retrátil"
        es: "Tabique montado con bisagras retráctil"
        en: "Retractable hinged mounted partition"
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Divisória.Sanfonada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Divisórias.Articuladas
      Definição:
        pt: "Divisória montada articulada sanfonada"
        es: "Tabique plegable montado con bisagras"
        en: "Folding hinged mounted partition"
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Divisória.Pivotante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Divisórias.Articuladas
      Definição:
        pt: "Divisória montada articulada pivotante"
        es: "Tabique pivotante montado con bisagras"
        en: "Pivoting hinged mounted partition"
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Gradil.de.Barra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Gradeamentos
      Definição:
        pt: "Gradil de barras chatas de aço estrutural de alta resistência. "
        es: "Rejas de barras planas de acero estructural de alta resistencia."
        en: "High strength structural steel flat bar grating."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems ]"
        classe.ifc: "[ IfcRailingFENCE ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Gradil.de.Arame
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Gradeamentos
      Definição:
        pt: "Gradil aramado de aço galvanizado. "
        es: "Rejas de alambre de acero galvanizado."
        en: "Galvanized steel wire grating."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems ]"
        classe.ifc: "[ IfcRailingFENCE ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Muro.Interno.Alto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Paredes.Moldadas
      Definição:
        pt: "Muro interior alto moldado In Loco com fôrmas em materiais moldáveis."
        es: "Pared interior alto moldeado In Loco con encofrado en materiales moldeables."
        en: "High interior wall molded In Loco with formwork in moldable materials."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Muro.Interno.Baixo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Paredes.Moldadas
      Definição:
        pt: "Muro interior baixo moldado In Loco com fôrmas em materiais moldáveis."
        es: "Pared interior baja moldeada In Loco con moldes de moldeo moldeables."
        en: "Low interior wall moulded In Loco with mouldable moulding moulds."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Muro.Externo.Alto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Paredes.Moldadas
      Definição:
        pt: "Muro exterior alto moldado In Loco com fôrmas em materiais moldáveis."
        es: "Pared exterior alta moldeada In Loco con moldes moldeables."
        en: "High exterior wall molded In Loco with moldable molds."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Muro.Externo.Baixo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Paredes.Moldadas
      Definição:
        pt: "Muro exterior baixo moldado In Loco com fôrmas em materiais moldáveis."
        es: "Pared exterior baja moldeada In Loco con moldes de moldeo moldeables."
        en: "Low exterior wall moulded In Loco with mouldable moulding moulds."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Parede.Interna.Alta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Paredes.Assentadas
      Definição:
        pt: "Paredes interiores altas (piso-teto) levantadas pela sobreposição de elementos unitários como blocos ou tijolos."
        es: "Paredes altas interiores (piso-techo) levantadas con elementos unitarios superpuestos como bloques o ladrillos."
        en: "Tall interior walls (floor-ceiling) raised by overlapping unitary elements such as blocks or bricks."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Parede.Interna.Baixa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Paredes.Assentadas
      Definição:
        pt: "Paredes interiores baixas tipo mureta levantadas pela sobreposição de elementos unitários como blocos ou tijolos."
        es: "Paredes bajas interiores levantadas por elementos unitarios superpuestos como bloques o ladrillos."
        en: "Low wall-like interior walls raised by overlapping unitary elements such as blocks or bricks."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Parede.Externa.Alta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Paredes.Assentadas
      Definição:
        pt: "Paredes exteriores altas tipo muro de divisa de elementos unitários como blocos ou tijolos."
        es: "Paredes exteriores altas tipo muro divisor de elementos unitarios como bloques o ladrillos."
        en: "High exterior walls like boundary wall of unitary elements such as blocks or bricks."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Parede.Externa.Baixa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Vedação
        Niv4: Paredes.Assentadas
      Definição:
        pt: "Paredes exteriores baixas tipo mureta levantadas pela sobreposição de elementos unitários como blocos ou tijolos."
        es: "Paredes exteriores bajas levantadas por la superposición de elementos unitarios como bloques o ladrillos."
        en: "Low wall-like exterior walls raised by the overlapping of unitary elements such as blocks or bricks."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Cornija
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Frisos
      Definição:
        pt: "Friso tipo cornija de parede."
        es: "Friso ornamental tipo cornisa de pared."
        en: "Wall cornice type frieze."
      Elementos:
        categoria.revit: "[ OST_Cornices ]"
        classe.ifc: "[ IfcOpeningElementRECESS ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Borda.Laje
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Frisos
      Definição:
        pt: "Friso tipo borda de laje saliente."
        es: "Friso ornamental tipo borde de losa sobresaliente."
        en: "Frieze type edge of protruding slab."
      Elementos:
        categoria.revit: "[ OST_EdgeSlab ]"
        classe.ifc: "[ IfcSlab ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Nicho.Entalhado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Frisos
      Definição:
        pt: "Friso tipo entalhes estriados."
        es: "Friso ornamental tipo moldura ranurada."
        en: "Grooved notch type trim."
      Elementos:
        categoria.revit: "[ OST_Reveals ]"
        classe.ifc: "[ IfcOpeningElementRECESS ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Painel.Maciço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Núcleo
      Definição:
        pt: "Painel pré-fabricado de concreto de alto desempenho maciço."
        es: "Panel sólido de hormigón prefabricado de alto rendimiento."
        en: "Solid high performance precast concrete panel."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallCoreLayer ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Painel.Alveolar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Núcleo
      Definição:
        pt: "Painel pré-fabricado de concreto protendido alveolar."
        es: "Panel prefabricado de hormigón pretensado en nido de abeja."
        en: "Precast honeycomb prestressed concrete panel."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallCoreLayer ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Parede.CA
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Núcleo
      Definição:
        pt: "Paredes estruturais moldadas in loco de concreto armado. "
        es: "Muros estructurales moldeados in situ de hormigón armado."
        en: "Structural walls molded in situ of reinforced concrete."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallCoreLayer ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Bloco.CCA
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Núcleo
      Definição:
        pt: "Blocos de concreto celular autoclavado (CCA). Isolamento térmico e acústico para paredes de vedação."
        es: "Bloques de hormigón celular autoclavado (CCA). Aislamiento térmico y acústico para paredes internas no portantes."
        en: "Autoclaved aerated concrete (CCA) blocks. Thermal and acoustic insulation for sealing walls."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallCoreLayer ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Bloco.Concreto.Estrutural
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Núcleo
      Definição:
        pt: "Blocos de concreto estrutural."
        es: "Bloques de hormigón portantes."
        en: "Structural concrete blocks."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallCoreLayer ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Bloco.Concreto.Vedação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Núcleo
      Definição:
        pt: "Blocos de concreto para vedação."
        es: "Bloques de hormigón para cerramientos."
        en: "Concrete blocks for sealing."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallCoreLayer ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Bloco.Gesso.Maciço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Núcleo
      Definição:
        pt: "Blocos de gesso maciço para paredes internas não portantes. Rapidez de execução e obtenção de parede limpa e lisa."
        es: "Bloques de yeso macizo para paredes internas no portantes. Rapidez de ejecución y obtención de una pared limpia y lisa."
        en: "Solid plaster blocks for non-load-bearing internal walls. Speed of execution and obtaining a clean and smooth wall."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallCoreLayer ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Bloco.Gesso.Alveolar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Núcleo
      Definição:
        pt: "Blocos de gesso vazado para paredes internas não portantes. Rapidez de execução e obtenção de parede limpa e lisa."
        es: "Bloques de yeso huecos para paredes internas no portantes. Rapidez de ejecución y obtención de una pared limpia y lisa."
        en: "Hollow plaster blocks for non-load-bearing internal walls. Speed of execution and obtaining a clean and smooth wall."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallCoreLayer ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Tijolo.Comúm
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Núcleo
      Definição:
        pt: "Blocos de tijolo cerâmico común. De acordo a Norma NBR 15270-1."
        es: "Bloques cerámicos común. Según la norma NBR 15270-1."
        en: "Communal Ceramic Brick Blocks According to NBR 15270-1 Standard."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallCoreLayer ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Tijolo.Laminado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Núcleo
      Definição:
        pt: "Blocos de tijolo cerâmico maciço para alvenarias aparentes."
        es: "Bloques cerámicos macizos para mampostería a la vista."
        en: "Solid ceramic brick blocks for exposed masonry."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallCoreLayer ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Tijolo.Refratário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Núcleo
      Definição:
        pt: "Blocos cerâmicos refratários para fornos, lareiras ou exposição ao fogo."
        es: "Bloques cerámicos refractários para hornos, hogares o expuestos al fuego. "
        en: "Refractory ceramic blocks for ovens, fireplaces or exposure to fire."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallCoreLayer ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Tijolo.Ecológico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Núcleo
      Definição:
        pt: "Blocos de tijolo furado de solo-cimento prensado em prensa hidráulica, com encaixe vertical tipo macho e fêmea, dispensa argamassa de assentamento. Chamado 'Tijolito', foi desenvolvido pela Andrade Gutierrez e o prof. João B. Santos de Assis da PUC Minas."
        es: "Bloques de ladrillo perforados de suelo-cemento con encaje vertical tipo machihembrado, no necesita mortero de asentar. Llamado 'Tijolito', fue desarrollado por Andrade Gutierrez y el prof. João B. Santos de Assis de PUC Minas."
        en: "Blocks of perforated soil-cement brick pressed in hydraulic press, with vertical groove type tongue and groove, no laying mortar required. Called 'Tijolito', it was developed by Andrade Gutierrez and prof. João B. Santos de Assis from PUC Minas."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallCoreLayer ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Bloco.Furado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Núcleo
      Definição:
        pt: "Blocos de tijolo cerâmico furado e com ranhuras na superfícies. Também chamado tijolo baiano. De acordo a Norma NBR 15270-1."
        es: "Bloques de ladrillo cerámico perforados y ranurados en las superficies. También llamado ladrillo bahiano. Según la norma NBR 15270-1."
        en: "Ceramic brick blocks drilled and grooved on the surfaces. Also called Bahian brick. According to NBR 15270-1 Standard."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallCoreLayer ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Canaleta.J
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Núcleo
      Definição:
        pt: "Canaleta cerâmica J para construção de cintas e finalização da borda da laje."
        es: "Canaleta cerámica con forma de J."
        en: "Ceramic channel J for construction of straps and finishing the edge of the slab."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallCoreLayer ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Canaleta.U
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Núcleo
      Definição:
        pt: "Canaleta cerâmica U para construção de vergas e contravergas em aberturas de paredes."
        es: "Canaleta cerámica con forma de U."
        en: "Ceramic U channel for construction of lintels and counterlintels in wall openings."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallCoreLayer ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Cobogô
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Núcleo
      Definição:
        pt: "Bloco de tijolo vazado para fachadas ou interiores. Podem ser rústicos ou esmaltados. O nome 'Cobogó' refere-se aos seus criadores Coimbra, Boeckmann e de Góis."
        es: "Bloque de ladrillo hueco para fachadas ou interiores. Pueden ser rústicas o acristaladas. El nombre 'Cobogó' hace referencia a sus creadores Coimbra, Boeckmann y Góis."
        en: "Hollow brick block for facades or interiors. They can be rustic or glazed. The name 'Cobogó' refers to its creators Coimbra, Boeckmann and Góis."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallCoreLayer ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Tijolo.Vidro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Núcleo
      Definição:
        pt: "Bloco de tijolo de vidro para fachadas ou interiores."
        es: "Bloques de vidrio para fachadas o interiores."
        en: "Glass brick block for facades or interiors."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallCoreLayer ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Assentamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Camada
      Definição:
        pt: "Argamassa para assentar tijolos em paredes."
        es: "Mortero colocar ladrillos en paredes."
        en: "Mortar to put brick in walls."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsSubstrate : OST_FloorsSubstrate ]"
        classe.ifc: "[ IfcCoveringMEMBRANE ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Colante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Camada
      Definição:
        pt: "Argamassa para colar peças cerámicas ou porcelanatos em paredes."
        es: "Mortero para pegar piezas cerámicas o porcelanatos en paredes."
        en: "Mortar to glue ceramic or porcelain tiles to walls."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsSubstrate : OST_FloorsSubstrate ]"
        classe.ifc: "[ IfcCoveringMEMBRANE ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Isolante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Camada
      Definição:
        pt: "Argamassa polimérica para camadas de isolamento."
        es: "Mortero polimérico para capas aislantes."
        en: "Polymeric mortar for insulation layers."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsInsulation : OST_FloorsInsulation ]"
        classe.ifc: "[ IfcCoveringINSULATION ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Baritada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Camada
      Definição:
        pt: "Argamassa utilizada para proteção radiológica. Usar em paredes de salas de radioterapia, radiologia, medicina nuclear de centros de saúde."
        es: "Mortero utilizado para protección radiológica. Usar en paredes de salas de radioterapia, radiología, medicina nuclear de centros de salud."
        en: "Mortar used for radiological protection. Use on walls of radiotherapy, radiology, nuclear medicine rooms of health centers."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsInsulation : OST_FloorsInsulation ]"
        classe.ifc: "[ IfcCoveringINSULATION ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Graute.Parede
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Camada
      Definição:
        pt: "Argamassa de grauteamento para preenchimento de cavidades em estruturas."
        es: "Mortero de rejuntado para el relleno de cavidades en estructuras."
        en: "Grouting mortar for filling cavities in structures."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsSubstrate ]"
        classe.ifc: "[ IfcCoveringTOPPING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Chapisco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Camada
      Definição:
        pt: "Argamassa para chapiscar paredes."
        es: "Mortero para salpicar paredes."
        en: "Mortar for plastering walls."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsSubstrate ]"
        classe.ifc: "[ IfcCoveringTOPPING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Emboço
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Camada
      Definição:
        pt: "Argamassa para de emboço regularizadora da superfície da parede."
        es: "Mortero para enlucir la superficie a regularizar las paredes."
        en: "Mortar for plastering the wall surface."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsSubstrate ]"
        classe.ifc: "[ IfcCoveringTOPPING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Reboco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Camada
      Definição:
        pt: "Argamassa para reboco final da parede."
        es: "Mortero para enlucido final de las paredes."
        en: "Mortar for final plaster of the wall."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsSubstrate ]"
        classe.ifc: "[ IfcCoveringTOPPING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Emassamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Camada
      Definição:
        pt: "Camada de finalização superficial da parede, aplicada antes da pintura."
        es: "Capa de finalización superficial de la pared, aplicada antes de la pintura."
        en: "Surface finishing coat of the wall, applied before painting."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsSubstrate ]"
        classe.ifc: "[ IfcCoveringTOPPING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Pintura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Camada
      Definição:
        pt: "Camada de finalização superficial com pintura."
        es: "Capa de finalización superficial de la pared con pintura."
        en: "Surface finishing layer of the wall with paint."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsSubstrate ]"
        classe.ifc: "[ IfcCoveringTOPPING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Ar.Térmica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Cavidade
      Definição:
        pt: "Camada de cavidade de ar na parede para finalidade térmica."
        es: "Cámara de aire en la pared para finalidad térmica."
        en: "Air cavity layer on the wall for thermal purpose."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsInsulation ]"
        classe.ifc: "[ IfcCoveringINSULATION ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Ar.Acústica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Cavidade
      Definição:
        pt: "Camada de cavidade de ar na parede para finalidade acústica."
        es: "Cámara de aire en la pared para finalidad acústica."
        en: "Air cavity layer on the wall for acoustic purpose."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsInsulation ]"
        classe.ifc: "[ IfcCoveringINSULATION ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Parede.Cerâmica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Paginada
      Definição:
        pt: "Revestimento de peças cerâmicas paginadas na parede."
        es: "Revestimiento de piezas cerámicas paginadas en la pared."
        en: "Coating of ceramic pieces paginated on the wall."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsFinish1 : OST_WallsFinish2 ]"
        classe.ifc: "[ IfcCoveringCLADDING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Parede.Porcelanato
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Paginada
      Definição:
        pt: "Revestimento de peças de porcelanato paginados na parede."
        es: "Revestimiento de gres porcelánico paginada en la pared."
        en: "Coating of porcelain tiles paginated on the wall."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsFinish1 : OST_WallsFinish2 ]"
        classe.ifc: "[ IfcCoveringCLADDING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Parede.Azulejada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Paginada
      Definição:
        pt: "Revestimento formado por peças de azulejos para superfícies impermeáveis como banheiros ou cómodos hidráulicos."
        es: "Revestimiento formado por piezas de baldosas para superficies impermeables como baños o locales con instalaciones hidráulicas."
        en: "Coating formed by tile pieces for impermeable surfaces such as bathrooms or hydraulic rooms."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsFinish1 : OST_WallsFinish2 ]"
        classe.ifc: "[ IfcCoveringCLADDING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Parede.Hidráulica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Paginada
      Definição:
        pt: "Revestimento formado por peças de ladrilhos vítreos para superfícies impermeáveis como banheiros ou cómodos hidráulicos."
        es: "Revestimiento formado por piezas de baldosas vítreas para superficies impermeables como baños o locales con instalaciones hidráulicas."
        en: "Coating formed by pieces of vitreous tiles for impermeable surfaces such as bathrooms or hydraulic rooms."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsFinish1 : OST_WallsFinish2 ]"
        classe.ifc: "[ IfcCoveringCLADDING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Parede.Lambri
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Paginada
      Definição:
        pt: "Revestimento projetado com réguas de madeira, MDF, PVC, gesso ou material metálico. "
        es: "Revestimiento projetado con tablas finas de madera, MDF, PVC, yeso o material metálico."
        en: "Coating designed with wooden rulers, MDF, PVC, plaster or metallic material."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsFinish1 : OST_WallsFinish2 ]"
        classe.ifc: "[ IfcCoveringCLADDING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Parede.Emplacada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Paginada
      Definição:
        pt: "Revestimento projetado com placas com função decorativa, acústica, térmica, etc."
        es: "Revestimiento projetado con placas con función decorativa, acústica, térmica, etc."
        en: "Coating designed with plates with decorative, acoustic, thermal function, etc."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsFinish1 : OST_WallsFinish2 ]"
        classe.ifc: "[ IfcCoveringCLADDING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Parede.Painel
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Paginada
      Definição:
        pt: "Painel projetado com função decorativa, acústica, térmica, etc."
        es: "Panel proyectado con parafunción decorativa, acústica, térmica, etc."
        en: "Panel designed with decorative, acoustic, thermal function, etc."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsFinish1 : OST_WallsFinish2 ]"
        classe.ifc: "[ IfcCoveringCLADDING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Parede.Alucobond
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Paginada
      Definição:
        pt: "Revestimento para paredes exteriores em sistemas ventilados ou diretamente aplicados. Alumínio composto (ACM) de alta resistência às intempéries, raios UV e corrosão. "
        es: "Revestimiento para paredes exteriores en sistemas ventilados o de aplicación directa. Aluminio compuesto (ACM) con alta resistencia a la intemperie, a los rayos UV y a la corrosión."
        en: "Coating for exterior walls in ventilated or directly applied systems. Composite aluminum (ACM) with high resistance to weathering, UV rays and corrosion."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsFinish1 : OST_WallsFinish2 ]"
        classe.ifc: "[ IfcCoveringCLADDING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Parede.Fachada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Parede.Paginada
      Definição:
        pt: "Revestimento para fachada ventilada formado por peças com camada fotocatalítica que decompõe materiais orgânicos facilitando a sua remoção pela chuva (hidrofilicidade). "
        es: "Revestimiento para fachada ventilada formado por piezas con capa fotocatalítica que descompone materiales orgánicos facilitando su lavado con el agua de lluvia. (hidrofilicidade)."
        en: "Coating for ventilated façade formed by pieces with a photocatalytic layer that decomposes organic materials facilitating their removal by rain (hydrophilicity)."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsFinish1 : OST_WallsFinish2 ]"
        classe.ifc: "[ IfcCoveringCLADDING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Piso.Colante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Camadas
      Definição:
        pt: "Argamassa para colar peças cerámicas ou porcelanatos em pisos."
        es: "Mortero para pegar piezas cerámicas o porcelanatos en pisos."
        en: "Mortar to glue ceramic or porcelain tiles to floors."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsSubstrate ]"
        classe.ifc: "[ IfcCoveringMEMBRANE ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Isolante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Camadas
      Definição:
        pt: "Argamassa polimérica para camadas de isolamento em pisos."
        es: "Mortero polimérico para capas aislantes de pisos."
        en: "Polymeric mortar for insulation floor layers."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsInsulation ]"
        classe.ifc: "[ IfcCoveringINSULATION ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Baritado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Camadas
      Definição:
        pt: "Argamassa utilizada para proteção radiológica em pisos. Usar em pisos de salas de radioterapia, radiologia, medicina nuclear de centros de saúde."
        es: "Mortero utilizado para protección radiológica. Usar en pisos de salas de radioterapia, radiología, medicina nuclear de centros de salud."
        en: "Mortar used for radiological protection. Use on floors of radiotherapy, radiology, nuclear medicine rooms of health centers."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsInsulation ]"
        classe.ifc: "[ IfcCoveringINSULATION ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Graute
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Camadas
      Definição:
        pt: "Argamassa de grauteamento para preenchimento de cavidades em pisos."
        es: "Mortero de rejuntado para el relleno de cavidades en pisos."
        en: "Grouting mortar for filling cavities in floors."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsSubstrate ]"
        classe.ifc: "[ IfcCoveringTOPPING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Lastro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Camadas
      Definição:
        pt: "Argamassa utilizada para contrapisos e camadas de lastro em pisos."
        es: "Mortero usado para las capas de lastre en los suelos."
        en: "Mortar used for subfloors and ballast layers on floors."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsSubstrate ]"
        classe.ifc: "[ IfcCoveringMEMBRANE ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Contrapiso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Camadas
      Definição:
        pt: "Argamassa para os contrapisos."
        es: "Mortero para los contrapisos."
        en: "Mortar for the subfloors."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsSubstrate ]"
        classe.ifc: "[ IfcCoveringTOPPING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Manta.Piso.Acústico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Manta
      Definição:
        pt: "Camada de membrana contínua tipo manta isolante acústica."
        es: "Manta aislante acústica tipo capa de membrana continua."
        en: "Continuous membrane layer type acoustic insulating blanket."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsMembrane ]"
        classe.ifc: "[ IfcCoveringMEMBRANE ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Manta.Piso.Hidrófugo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Mantas
      Definição:
        pt: "Camada de membrana contínua tipo manta isolante hidrófuga."
        es: "Manta aislante hidrófuga tipo capa de membrana continua."
        en: "Continuous membrane layer type water-repellent insulating blanket."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsMembrane ]"
        classe.ifc: "[ IfcCoveringMEMBRANE ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Manta.Piso.Térmico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Mantas
      Definição:
        pt: "Camada de membrana contínua tipo manta isolante térmica."
        es: "Manta aislante térmica tipo capa de membrana continua."
        en: "Continuous membrane layer type thermal insulating blanket."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsMembrane ]"
        classe.ifc: "[ IfcCoveringMEMBRANE ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Tátil.Alerta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Acessibilidade
      Definição:
        pt: "Camada de piso acessível tátil de alerta."
        es: "Capa de banda de rodadura accesible de alerta táctil."
        en: "Tactile alert accessible tread layer."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Tátil.Direcional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Acessibilidade
      Definição:
        pt: "Camada de piso acessível tátil de direção."
        es: "Capa de banda de rodadura accesible direccional táctil."
        en: "Tactile directional accessible tread layer."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Asfaltado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Resistentes
      Definição:
        pt: "Camada de piso de alta resistência asfaltado de alta resistência para tráfico veicular."
        es: "Capa de suelo asfáltico de alta resistencia para el tráfico rodado."
        en: "High resistance asphalt floor layer of high resistance for vehicular traffic."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Concretado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Resistentes
      Definição:
        pt: "Camada de piso de alta resistência concretado para tráfico veicular."
        es: "Capa de suelo hormigonado de alta resistencia para el tráfico rodado."
        en: "Layer of high-strength concreted floor for vehicular traffic."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Automotivo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Resistentes
      Definição:
        pt: "Camada de piso de alta resistência de placas para suporte veicular."
        es: "Capa de piso de placa de alta resistencia para soporte de vehículos."
        en: "High strength plate floor layer for vehicle support."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Bloquete.Carro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Resistentes
      Definição:
        pt: "Camada de piso drenante de bloquetes de concreto de alta resistência para suporte veicular."
        es: "Capa de piso drenante de bloques de concreto de alta resistencia para soporte vehicular."
        en: "Draining floor layer of high-strength concrete blocks for vehicular support."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Intertravado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Drenantes
      Definição:
        pt: "Camada de piso intertravado para calçadas de pedestres."
        es: "Capa de piso entrelazada para aceras peatonales."
        en: "Interlocking floor layer for pedestrian sidewalks."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Fulget
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Drenantes
      Definição:
        pt: "Camada de piso drenante tipo fulget para jardins, piscinas e exteriores."
        es: "Capa de suelo drenante tipo fulget para jardines, piscinas y exteriores."
        en: "Fulget-type draining floor layer for gardens, swimming pools and outdoors."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Bloquete.Grama
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Drenantes
      Definição:
        pt: "Camada de piso drenante tipo bloquetes vazados para permitir o crescimento de grama entre as peças."
        es: "Capa de drenaje de piso tipo bloques huecos para permitir que el césped crezca entre las piezas."
        en: "Draining floor layer type hollow blocks to allow grass to grow between the pieces."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Cerâmico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Paginados
      Definição:
        pt: "Camada de piso paginado em peças cerâmicas."
        es: "Capa de pavimento paginado en piezas cerámicas."
        en: "Layer of paginated flooring in ceramic pieces."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Porcelanato
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Paginados
      Definição:
        pt: "Camada de piso paginado em peças de porcelanato."
        es: "Capa de suelo paginado en gres porcelánico."
        en: "Layer of paginated floor in porcelain tiles."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Taco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Paginados
      Definição:
        pt: "Camada de piso de taco de madeira."
        es: "Capa de suelo de parquet de madera."
        en: "Wooden parquet floor layer."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Vinílico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Paginados
      Definição:
        pt: "Camada de piso vinílico."
        es: "Capa de suelo de vinilo."
        en: "Vinyl flooring layer."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Pedra.Natural
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Paginados
      Definição:
        pt: "Camada de piso de pedra natural, tipo granitos, mármores, ardózias, etc."
        es: "Capa de pavimentos de piedra natural, como granitos, mármoles, pizarras, etc."
        en: "Layer of natural stone flooring, such as granites, marbles, slates, etc."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Pedra.Sintética
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Paginados
      Definição:
        pt: "Camada de piso de pedras sintéticas tipo Silestone, "
        es: "Capa de rodadura de piedra sintética tipo Silestone,"
        en: "Silestone type synthetic stone tread layer,"
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Elevado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Paginados
      Definição:
        pt: "Camada de piso elevados para escritórios e datacenters."
        es: "Capa de piso elevado para oficinas y centros de datos."
        en: "Raised floor layer for offices and data centers."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Vidro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Paginados
      Definição:
        pt: "Camada de piso de elementos translúcidos ou transparentes como bloques de vidros ou vidros especiais."
        es: "Capa de suelo de elementos translúcidos o transparentes como bloques de vidrio o vidrios especiales."
        en: "Floor layer of translucent or transparent elements such as glass blocks or special glass."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Gradil
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Paginados
      Definição:
        pt: "Camada de piso de elemento gradil de aço carbono de alta resistência SAE 1045 e perfis estruturais."
        es: "Capa de suelo de elemento tipo reja de acero carbono de alta resistencia SAE 1045 y perfiles estructurales."
        en: "Floor layer of SAE 1045 high-strength carbon steel grating element and structural profiles."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Carpete
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Contínuos
      Definição:
        pt: "Camada de piso de material têxtil tipo carpetes."
        es: "Capa de suelo de material textil como alfombras."
        en: "Floor layer of textile material such as carpets."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Cimentado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Contínuos
      Definição:
        pt: "Camada de piso contínuos cimentados."
        es: "Capa de suelo cementado macizo."
        en: "Solid cemented floor layer."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Piso.Gramado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pisos.Contínuos
      Definição:
        pt: "Camada de pisos verdes de grama natural ou artificial."
        es: "Capa de suelos verdes de césped natural o artificial."
        en: "Layer of green floors of natural or artificial grass."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Rodapé.Cerâmico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Rodapés.Paginados
      Definição:
        pt: "Rodapé para piso paginado em peças cerâmicas."
        es: "Zócalo paginado en piezas cerámicas."
        en: "Skirting board for paginated floor in ceramic pieces."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringSKIRTINGBOARD ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Rodapé.Porcelanato
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Rodapés.Paginados
      Definição:
        pt: "Rodapé para piso paginado em peças de porcelanato."
        es: "Zócalo paginado en gres porcelánico."
        en: "Skirting board for paginated floor in porcelain tiles."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringSKIRTINGBOARD ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Rodapé.Taco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Rodapés.Paginados
      Definição:
        pt: "Rodapé para piso de taco de madeira."
        es: "Zócalo de parquet de madera."
        en: "Baseboard for wooden parquet floor."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringSKIRTINGBOARD ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Rodapé.Vinílico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Rodapés.Paginados
      Definição:
        pt: "Rodapé para piso vinílico."
        es: "Zócalo de piso vinílico."
        en: "Baseboard for vinyl floor."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringSKIRTINGBOARD ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Rodapé.Pedra.Natural
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Rodapés.Paginados
      Definição:
        pt: "Rodapé para piso de pedra natural, tipo granitos, mármores, ardózias, etc."
        es: "Zócalo de piedra natural, como granitos, mármoles, pizarras, etc."
        en: "Skirting board for natural stone flooring, such as granites, marbles, slates, etc."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringSKIRTINGBOARD ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Rodapé.Pedra.Sintética
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Rodapés.Paginados
      Definição:
        pt: "Rodapé para piso de pedras sintéticas tipo Silestone, "
        es: "Zócalo de piedra sintética tipo Silestone,"
        en: "Skirting board for synthetic stone floor type Silestone,"
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 ]"
        classe.ifc: "[ IfcCoveringSKIRTINGBOARD ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Pintura.Primer
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pinturas
      Definição:
        pt: "Demãos de pintura de base usada para preparar a superfície da parede selando porosidades."
        es: "Capas de pintura base utilizadas para preparar la superficie de la pared sellando las porosidades."
        en: "Coats of base paint used to prepare the wall surface by sealing porosities."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsFinish1 : OST_WallsFinish2 ]"
        classe.ifc: "[ IfcCoveringCOPING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Pintura.Proteção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pinturas
      Definição:
        pt: "Demãos de pintura de proteção anticorrosiva."
        es: "Capas de pintura de protección anticorrosión."
        en: "Coats of corrosion protection paint."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsFinish1 : OST_WallsFinish2 ]"
        classe.ifc: "[ IfcCoveringCOPING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Pintura.Demão.1
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pinturas
      Definição:
        pt: "Demão 1 de pintura de finalização do revestimento, aplicar depois das demãos de primer."
        es: "Primeira mano de pintura, aplicar después de la capa de imprimación."
        en: "Coat 1 of finishing paint of the coating, apply after the primer coats."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsFinish1 : OST_WallsFinish2 ]"
        classe.ifc: "[ IfcCoveringCOPING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Pintura.Demão.2
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pinturas
      Definição:
        pt: "Demão 2 de pintura de finalização do revestimento, aplicar depois da demão 1."
        es: "Segunda mano de pintura, aplicar después de la primera mano."
        en: "Coat 2 of paint finishing the coating, apply after coat 1."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsFinish1 : OST_WallsFinish2 ]"
        classe.ifc: "[ IfcCoveringCOPING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Pintura.Demão.Final
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Pinturas
      Definição:
        pt: "Demão de finalização de pintura, aplicar depois da demão 1 ou 2 conforme necessidade."
        es: "Mano final de pintura, aplicar después de mano 1 o 2 según la necesidad."
        en: "Coat of paint finish, apply after coat 1 or 2 as needed."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_WallsFinish1 : OST_WallsFinish2 ]"
        classe.ifc: "[ IfcCoveringCOPING ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Gesso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Gessos
      Definição:
        pt: "Forro de gesso aplicado sobre o teto."
        es: "Cielorraso con revestimiento de yeso aplicado."
        en: "Plaster ceiling applied over the ceiling."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_CeilingsFinish1 : OST_CeilingsFinish2 ]"
        classe.ifc: "[ IfcCoveringCEILING ]"
      Códigos:
        código.abnt: "[ 3E.16.04 ]"

    - Classe: Gesso.Placa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Gessos
      Definição:
        pt: "Forro em placas de gesso."
        es: "Cielorraso con revestimiento de placas de yeso."
        en: "Plasterboard lining."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_CeilingsFinish1 : OST_CeilingsFinish2 ]"
        classe.ifc: "[ IfcCoveringCEILING ]"
      Códigos:
        código.abnt: "[ 3E.16.04 ]"

    - Classe: Gesso.Acartonado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Camadas
        Niv4: Gessos
      Definição:
        pt: "Chapa de gesso acartonado para construções à seco."
        es: "Lámina de paneles de yeso para construcción en seco."
        en: "Drywall sheet for dry construction."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Placa.Eucatex
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Emplacados
        Niv4: Placas.Moduladas
      Definição:
        pt: "Chapa para divisória formada por miolo em colneia e chapas feitas a partir de fibras de eucalipto."
        es: "Lámina para tabique formada por núcleo de córnea y láminas de fibras de eucalipto."
        en: "Sheet for partition formed by core, honeycomb and sheets made from eucalyptus fibers."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Placa.Metálica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Emplacados
        Niv4: Placas.Moduladas
      Definição:
        pt: "Chapa para paredes exteriores em sistemas ventilados ou diretamente aplicados. Alumínio composto (ACM) de alta resistência às intempéries, raios UV e corrosão. "
        es: "Lámina para paredes exteriores en sistemas ventilados o de aplicación directa. Aluminio compuesto (ACM) con alta resistencia a la intemperie, a los rayos UV y a la corrosión."
        en: "Sheet for exterior walls in ventilated or directly applied systems. Composite aluminum (ACM) with high resistance to weathering, UV rays and corrosion."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Placa.Alumínio.Composto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Emplacados
        Niv4: Placas.Moduladas
      Definição:
        pt: "Chapa para paredes exteriores em sistemas ventilados ou diretamente aplicados. Alumínio composto (ACM) de alta resistência às intempéries, raios UV e corrosão. "
        es: "Lámina para paredes exteriores en sistemas ventilados o de aplicación directa. Aluminio compuesto (ACM) con alta resistencia a la intemperie, a los rayos UV y a la corrosión."
        en: "Sheet for exterior walls in ventilated or directly applied systems. Composite aluminum (ACM) with high resistance to weathering, UV rays and corrosion."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Placa.Laminada.TS
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Emplacados
        Niv4: Placas.Moduladas
      Definição:
        pt: "Chapa de Laminado Estrutural TS (fórmica maciça) para divisórias sanitárias."
        es: "TS Lámina Laminada Estructural (formica maciza) para tabiques sanitarios."
        en: "TS Structural Laminate Sheet (solid formica) for sanitary partitions."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Placa.Cimentícia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Emplacados
        Niv4: Placas.Moduladas
      Definição:
        pt: "Chapa para paredes exteriores em sistemas ventilados ou diretamente aplicados. Produzida com núcleo de cimento Portland aditivado e faces recobertas por malha de fibra de vidro."
        es: "Lámina para paredes exteriores en sistemas ventilados o de aplicación directa. Producido con núcleo de cemento Portland con aditivos y caras recubiertas por malla de fibra de vidrio."
        en: "Sheet for exterior walls in ventilated or directly applied systems. Produced with Portland cement core with additives and faces covered by fiberglass mesh."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Placa.Gesso.Acartonado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Emplacados
        Niv4: Placas.Moduladas
      Definição:
        pt: "Chapa de gesso acartonado para construções à seco."
        es: "Lámina de paneles de yeso para construcción en seco."
        en: "Drywall sheet for dry construction."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Placa.Pedra
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Emplacados
        Niv4: Placas.Moduladas
      Definição:
        pt: "Chapa de pedra mármore ou granito para divisórias sanitárias."
        es: "Lámina de piedra de mármol o granito para tabiques sanitarios."
        en: "Marble or granite stone sheet for sanitary partitions."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Placa.EPS
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Emplacados
        Niv4: Placas.Moduladas
      Definição:
        pt: "Forro modular leve de placas de Isopor."
        es: "Cielorraso modular ligero de placas de espuma de poliestireno."
        en: "Lightweight modular lining of Styrofoam plates."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_CeilingsFinish1 : OST_CeilingsFinish2 ]"
        classe.ifc: "[ IfcCoveringCEILING ]"
      Códigos:
        código.abnt: "[ 3E.16.04 ]"

    - Classe: Placa.Mineral
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Emplacados
        Niv4: Placas.Moduladas
      Definição:
        pt: "Forro modular de placas de lás minerais bio-solúveis, argila, perlita e aglomerantes orgãnicos com bom desempenho acústico e resistência ao fogo."
        es: "Cielorraso modular de tableros de lana mineral biosoluble, arcilla, perlita y aglutinantes orgánicos con buen rendimiento acústico y resistencia al fuego."
        en: "Modular lining of bio-soluble mineral wool boards, clay, perlite and organic binders with good acoustic performance and fire resistance."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_CeilingsFinish1 : OST_CeilingsFinish2 ]"
        classe.ifc: "[ IfcCoveringCEILING ]"
      Códigos:
        código.abnt: "[ 3E.16.04 ]"

    - Classe: Placa.Espuma
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Emplacados
        Niv4: Placas.Acústicas
      Definição:
        pt: "Forro acústico adesivado tipo placa de espuma acústica."
        es: "Cielorraso de espuma acústica adhesivada."
        en: "Adhesive acoustic ceiling type acoustic foam board."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_CeilingsFinish1 : OST_CeilingsFinish2 ]"
        classe.ifc: "[ IfcCoveringCEILING ]"
      Códigos:
        código.abnt: "[ 3E.16.04 ]"

    - Classe: Placa.3D
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Emplacados
        Niv4: Placas.Acústicas
      Definição:
        pt: "Forro acústico adesivado tipo placa com volumetrias 3D piramidais e formatos diversos para absorção sonora."
        es: "Cielorraso acústico de placas adhesivadas con volúmenes piramidales 3D y varias formas para la absorción del sonido."
        en: "Adhesive acoustic ceiling type plate with 3D pyramidal volumes and various shapes for sound absorption."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_CeilingsFinish1 : OST_CeilingsFinish2 ]"
        classe.ifc: "[ IfcCoveringCEILING ]"
      Códigos:
        código.abnt: "[ 3E.16.04 ]"

    - Classe: Placa.Shell
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Emplacados
        Niv4: Placas.Acústicas
      Definição:
        pt: "Forro acústico adesivado tipo placa com formatos diversos para absorção sonora."
        es: "Cielorraso acústico de placas adhesivadas con varias formas para absorción acústica."
        en: "Adhesive acoustic ceiling type plate with various shapes for sound absorption."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_CeilingsFinish1 : OST_CeilingsFinish2 ]"
        classe.ifc: "[ IfcCoveringCEILING ]"
      Códigos:
        código.abnt: "[ 3E.16.04 ]"

    - Classe: Baffle.Cilíndrico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Emplacados
        Niv4: Placas.Acústicas
      Definição:
        pt: "Forro acústico suspenso tipo baffle cilíndrico para controle da inteligibilidade acústica."
        es: "Cielorraso acústico suspendido con deflector cilíndrico para el control de la inteligibilidad acústica."
        en: "Cylindrical baffle suspended acoustic ceiling for acoustic intelligibility control."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_CeilingsFinish1 : OST_CeilingsFinish2 ]"
        classe.ifc: "[ IfcCoveringCEILING ]"
      Códigos:
        código.abnt: "[ 3E.16.04 ]"

    - Classe: Baffle.Linear
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Emplacados
        Niv4: Placas.Acústicas
      Definição:
        pt: "Forro acústico suspenso tipo baffle linear para controle da inteligibilidade acústica."
        es: "Cielorraso acústico suspendido con deflector lineal para el control de la inteligibilidad acústica."
        en: "Linear baffle suspended acoustic ceiling for acoustic intelligibility control."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_CeilingsFinish1 : OST_CeilingsFinish2 ]"
        classe.ifc: "[ IfcCoveringCEILING ]"
      Códigos:
        código.abnt: "[ 3E.16.04 ]"

    - Classe: Nuvem.Quadrada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Emplacados
        Niv4: Placas.Acústicas
      Definição:
        pt: "Forro acústico suspenso tipo nuvem quadrada para controle da inteligibilidade acústica."
        es: "Cielorraso acústico suspendido tipo nube cuadrada para el control de la inteligibilidad acústica."
        en: "Suspended acoustic ceiling type square cloud for control of acoustic intelligibility."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_CeilingsFinish1 : OST_CeilingsFinish2 ]"
        classe.ifc: "[ IfcCoveringCEILING ]"
      Códigos:
        código.abnt: "[ 3E.16.04 ]"

    - Classe: Nuvem.Circular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Emplacados
        Niv4: Placas.Acústicas
      Definição:
        pt: "Forro acústico suspenso tipo nuvem cilíndrica para controle da inteligibilidade acústica."
        es: "Cielorraso acústico suspendido tipo nube cilíndrica para el control de la inteligibilidad acústica."
        en: "Cylindrical cloud-type suspended acoustic ceiling for acoustic intelligibility control."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_CeilingsFinish1 : OST_CeilingsFinish2 ]"
        classe.ifc: "[ IfcCoveringCEILING ]"
      Códigos:
        código.abnt: "[ 3E.16.04 ]"

    - Classe: Nuvem.Geométrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Emplacados
        Niv4: Placas.Acústicas
      Definição:
        pt: "Forro acústico suspenso tipo nuvem com geometrias diversas para controle da inteligibilidade acústica."
        es: "Cielorraso acústico suspendido tipo nube con diferentes geometrías para controlar la inteligibilidad acústica."
        en: "Suspended cloud-type acoustic ceiling with different geometries to control acoustic intelligibility."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_CeilingsFinish1 : OST_CeilingsFinish2 ]"
        classe.ifc: "[ IfcCoveringCEILING ]"
      Códigos:
        código.abnt: "[ 3E.16.04 ]"

    - Classe: Vidro.Temperado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Envidraçados
        Niv4: Vidros
      Definição:
        pt: "Chapa de vidro temperado."
        es: "Lámina de vidrio templado."
        en: "Tempered glass sheet."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Vidro.Laminado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Envidraçados
        Niv4: Vidros
      Definição:
        pt: "Chapa de vidro laminado."
        es: "Lámina de vidrio laminado."
        en: "Laminated glass sheet."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Vidro.Polarizado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Envidraçados
        Niv4: Vidros
      Definição:
        pt: "Chapa de vidro polarizado. Altera a transparência pela passagem de voltagem. Vidro duplo laminado e com um filme LCD (Liquid Cristal Display) intermedio."
        es: "Lámina de vidrio polarizado. Cambia la transparencia al pasar voltaje. Doble vidrio laminado y con una película LCD (Liquid Crystal Display) intermedia."
        en: "Polarized glass sheet. Changes transparency by passing voltage. Double laminated glass and with an intermediate LCD (Liquid Crystal Display) film."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Vidro.Low.E
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Envidraçados
        Niv4: Vidros
      Definição:
        pt: "Chapa de vidro de baixa emissividad. Reflete raios UV melhorando a sua capacidade de resistência térmica."
        es: "Lámina de vidrio de baja emisividad. Refleja los rayos UV mejorando su capacidad de resistencia térmica."
        en: "Low emissividad glass sheet. It reflects UV rays improving its thermal resistance capacity."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Vidro.Comúm
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Envidraçados
        Niv4: Vidros
      Definição:
        pt: "Chapa de vidro comúm."
        es: "Placa de vidrio común."
        en: "Common glass plate."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Vidro.Plumbífero
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Envidraçados
        Niv4: Vidros
      Definição:
        pt: "Chapa de vidro plumbífero para proteção contra os raios X nocivos à saúde. Tem alta capacidade de blindar radiações ionizantes."
        es: "Lámina de vidrio de plomo para protección contra rayos X nocivos para la salud. Tiene una alta capacidad para proteger la radiación ionizante."
        en: "Lead glass sheet for protection against X-rays harmful to health. It has a high capacity to shield ionizing radiation."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Vidro.Serigrafado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Envidraçados
        Niv4: Vidros
      Definição:
        pt: "Chapa de vidro Serigrafado que combina areas transparentes e opacas para o controle lumínico e solar."
        es: "Lámina de vidrio Serigrafado que combina areas transparentes y opacas para el control lumínico y solar."
        en: "Screen-printed glass sheet that combines transparent and opaque areas for light and solar control."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Guia.L
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Montagem
        Niv4: Guias.de.Montagem
      Definição:
        pt: "Perfil metálico de aço galvanizado Z 275 (275 g/m²). Espessura mínima de 0,50 mm, produzido de acordo à norma NBR 15217. Usado para reforçar cantos vivos de 90º."
        es: "Perfil metálico de acero galvanizado Z 275 (275 g/m²). Espesor mínimo de 0,50 mm, producido de acuerdo con la norma NBR 15217. Se utiliza para reforzar esquinas afiladas de 90º."
        en: "Z 275 galvanised steel metal profile (275 g/m²). Minimum thickness of 0.50 mm, produced in accordance with NBR 15217 standard. Used to reinforce 90º sharp corners."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Guia.U
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Montagem
        Niv4: Guias.de.Montagem
      Definição:
        pt: "Perfil metálico de aço galvanizado Z 275 (275 g/m²). Espessura mínima de 0,50 mm, produzido de acordo à norma NBR 15217. Usado para estruturar a divisória DryWall."
        es: "Perfil metálico de acero galvanizado Z 275 (275 g/m²). Espesor mínimo de 0,50 mm, producido de acuerdo con la norma NBR 15217. Se utiliza para estructurar la partición DryWall."
        en: "Z 275 galvanised steel metal profile (275 g/m²). Minimum thickness of 0.50 mm, produced in accordance with NBR 15217 standard. Used to structure the DryWall partition."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Guia.Montante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Montagem
        Niv4: Guias.de.Montagem
      Definição:
        pt: "Perfil metálico de aço galvanizado Z 275 (275 g/m²). Espessura mínima de 0,50 mm, produzido de acordo à norma NBR 15217. Usado para estruturar a divisória DryWall."
        es: "Perfil metálico de acero galvanizado Z 275 (275 g/m²). Espesor mínimo de 0,50 mm, producido de acuerdo con la norma NBR 15217. Se utiliza para estructurar la partición DryWall."
        en: "Z 275 galvanised steel metal profile (275 g/m²). Minimum thickness of 0.50 mm, produced in accordance with NBR 15217 standard. Used to structure the DryWall partition."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Parafuso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Fixadores
      Definição:
        pt: "Parafuso de montagem para sistemas de divisórias e forros."
        es: "Tornillo de montaje para sistemas de tabiques y techos."
        en: "Mounting screw for partition and ceiling systems."
      Elementos:
        categoria.revit: "[ OST_MEPAncillaryFraming ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Bucha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Fixadores
      Definição:
        pt: "Bucha."
        es: "Anclaje."
        en: "Bushing."
      Elementos:
        categoria.revit: "[ OST_MEPAncillaryFraming ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Fixador.Pinça
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Fixadores
      Definição:
        pt: "Fixador metálico tipo pinça."
        es: "Fijador metálico tipo pinza."
        en: "Metal clamp type clamp."
      Elementos:
        categoria.revit: "[ OST_MEPAncillaryFraming ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Fixador.Cantoneira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Fixadores
      Definição:
        pt: "Fixador metálico tipo cantoneira."
        es: "Fijador metálico tipo esquina."
        en: "Metallic bracket type fixer."
      Elementos:
        categoria.revit: "[ OST_MEPAncillaryFraming ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Conector
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Fixadores
      Definição:
        pt: "Conector metálico."
        es: "Conector metálico."
        en: "Metallic connector."
      Elementos:
        categoria.revit: "[ OST_MEPAncillaryFraming ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Puxador.Externo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Puxadores
      Definição:
        pt: "Puxador externo."
        es: "Pomo de abertura externo."
        en: "External handle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Puxador.Interno
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Puxadores
      Definição:
        pt: "Puxador interno."
        es: "Pomo de abertura interno."
        en: "Internal puller."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Tipo.Gancho
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Cabides
      Definição:
        pt: "Cabide tipo gancho."
        es: "Percha tipo gancho."
        en: "Hook type hanger."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Antifurto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Cabides
      Definição:
        pt: "Cabide antifurto."
        es: "Percha antirrobo."
        en: "Anti-theft hanger."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Multiponto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Fechaduras
      Definição:
        pt: "Trava a porta em vários pontos simultaneamente. Muito usada em portas blindadas."
        es: "Trava la puerta en varios puntos simultaneamente. Muy usada en puertas blindadas."
        en: "Locks the door at several points simultaneously. Widely used in armored doors."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Biométrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Fechaduras
      Definição:
        pt: "Usa biometria. Oferece alto nível de segurança e praticidade."
        es: "Usa biometría. Ofrece alto nivel de seguridad y practicidad."
        en: "Uses biometrics. It offers a high level of safety and practicality."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Cartão.Magnético
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Fechaduras
      Definição:
        pt: "Usa cartão magnético."
        es: "Usa tarjeta magnética."
        en: "Uses magnetic card."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Chave
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Fechaduras
      Definição:
        pt: "Usa chave como uma fechadura tradicional."
        es: "Usa llave como una cerradura tradicional."
        en: "Uses key like a traditional lock."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Alavanca.e.Trinco
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Maçanetas
      Definição:
        pt: "Maçaneta tipo alavanca com trinco."
        es: "Picaporte tipo palanca con llave."
        en: "Lever type handle with latch."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Alavanca
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Maçanetas
      Definição:
        pt: "Maçaneta tipo alavanca sem trinco."
        es: "Picaporte tipo palanca sin llave."
        en: "Lever type handle without latch."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Esférica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Maçanetas
      Definição:
        pt: "Maçaneta esférica."
        es: "Picaporte esférico."
        en: "Spherical handle."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Saída.Emergência
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Maçanetas
      Definição:
        pt: "Barra para portas de emergência."
        es: "Barra para portas de emergência."
        en: "Bar for emergency doors."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Barra.Reta.Sanitário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Barras.Apoio
      Definição:
        pt: "Barra para apoio em sanitários utilizada para promoção de acessibilidade conforme norma ABNT 9050."
        es: "Barra de apoyo en sanitarios utilizada para promover la accesibilidad según la norma ABNT 9050."
        en: "Bar for support in toilets used to promote accessibility according to ABNT 9050 standard."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Barra.Chuveiro.Sanitário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Barras.Apoio
      Definição:
        pt: "Barra para apoio em box de chuveiros com trecho horizonta e vertical utilizada para promoção de acessibilidade conforme norma ABNT 9050."
        es: "Barra de apoyo en cabinas de ducha con tramo horizontal y vertical utilizada para favorecer la accesibilidad según la norma ABNT 9050."
        en: "Support bar in shower boxes with horizontal and vertical section used to promote accessibility according to ABNT 9050 standard."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Barra.Cantonera.Sanitária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Barras.Apoio
      Definição:
        pt: "Barra para apoio em box sanitário para PNE em canto utilizada para promoção de acessibilidade conforme norma ABNT 9050."
        es: "Barra de apoyo en box sanitario para PNE en esquina, utilizada para promover la accesibilidad según norma ABNT 9050."
        en: "Bar for support in sanitary box for PNE in corner used to promote accessibility according to ABNT 9050 standard."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Barra.Angular.Sanitária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Barras.Apoio
      Definição:
        pt: "Barra para apoio em sanitários com trecho horizontal e trecho inclinado utilizada para promoção de acessibilidade conforme norma ABNT 9050."
        es: "Barra articulada de apoyo en sanitarios de tramo horizontal y tramo inclinado utilizada para favorecer la accesibilidad según la norma ABNT 9050."
        en: "Bar for support in toilets with horizontal section and inclined section used to promote accessibility according to ABNT 9050 standard."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Barra.Articulada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Barras.Apoio
      Definição:
        pt: "Barra para apoio lateral em sanitários utilizada para promoção de acessibilidade conforme norma ABNT 9050."
        es: "Barra articulada apoyo lateral en inodoros utilizada para promover la accesibilidad según la norma ABNT 9050."
        en: "Bar for lateral support in toilets used to promote accessibility according to ABNT 9050 standard."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Barra.Articulada.com.Coluna
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Barras.Apoio
      Definição:
        pt: "Barra para apoio lateral com reforço vertical em sanitários utilizada para promoção de acessibilidade conforme norma ABNT 9050."
        es: "Barra para apoyo lateral con refuerzo vertical en inodoros utilizada para favorecer la accesibilidad según la norma ABNT 9050."
        en: "Bar for lateral support with vertical reinforcement in toilets used to promote accessibility according to ABNT 9050 standard."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Automática
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Ferragens
        Niv4: Dobradiças
      Definição:
        pt: "Dobradiças automáticas tipo “self-closing” em liga especial de alumínio."
        es: "Bisagras automáticas de cierre automático en aleación especial de aluminio."
        en: "Automatic self-closing hinges in special aluminium alloy."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcDiscreteAccessory ]"
      Códigos:
        código.abnt: "[ 3E.26.22.04 ]"

    - Classe: Bancada.Banheiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Bancadas
        Niv4: Bancadas.Residenciais
      Definição:
        pt: "Bancada de apóio para equipamento sanitário."
        es: "Bancada de apoyo para equipos sanitarios."
        en: "Bench support for sanitary equipment."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"
      Códigos:
        código.abnt: "[ 3E.38.16 ]"

    - Classe: Bancada.Cozinha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Bancadas
        Niv4: Bancadas.Residenciais
      Definição:
        pt: "Bancada de apóio para equipamento de cozinhas e copas."
        es: "Bancada de apoyo para equipos de cocina y despensa."
        en: "Support bench for kitchen and pantry equipment."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"
      Códigos:
        código.abnt: "[ 3E.38.16 ]"

    - Classe: Bancada.Bar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Bancadas
        Niv4: Bancadas.Residenciais
      Definição:
        pt: "Bancada de apóio para equipamento de bares."
        es: "Bancada de apoyo para equipos de bares."
        en: "Bench support for bar equipment."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"
      Códigos:
        código.abnt: "[ 3E.38.16 ]"

    - Classe: Bancada.Ilha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Bancadas
        Niv4: Bancadas.Laboratoriais
      Definição:
        pt: "Bancada de trabalho e apóio para equipamentos de laboratórios situada centralmente no espaço."
        es: "Bancada de trabajo y soporte para equipos de laboratorio situados en el centro del espacio."
        en: "Workbench and support for laboratory equipment located centrally in the space."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"
      Códigos:
        código.abnt: "[ 3E.38.16 ]"

    - Classe: Bancada.Seca
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Bancadas
        Niv4: Bancadas.Laboratoriais
      Definição:
        pt: "Bancada de trabalho e apóio para equipamento de laboratório simples."
        es: "Bancada de trabajo y soporte para equipos de laboratorio sencillos."
        en: "Workbench and support for simple laboratory equipment."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"
      Códigos:
        código.abnt: "[ 3E.38.16 ]"

    - Classe: Bancada.Química
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Bancadas
        Niv4: Bancadas.Laboratoriais
      Definição:
        pt: "Bancada de trabalho e apóio para equipamento de laboratório de química que pode necessitar desagues e instalações especiais."
        es: "Bancada de trabajo y soporte para equipos de laboratorio de química que pueden requerir drenajes e instalaciones especiales."
        en: "Workbench and support for chemistry laboratory equipment that may require special drains and installations."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"
      Códigos:
        código.abnt: "[ 3E.38.16 ]"

    - Classe: Bancada.Biológica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Bancadas
        Niv4: Bancadas.Laboratoriais
      Definição:
        pt: "Bancada de trabalho e apóio equipamento de laboratório biológico que pode necessitar instalações especiais."
        es: "Bancada de trabajo y soporte para equipos de laboratorio biológico que puedan requerir instalaciones especiales."
        en: "Workbench and support biological laboratory equipment that may require special facilities."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"
      Códigos:
        código.abnt: "[ 3E.38.16 ]"

    - Classe: Janela.Abertura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo vão aberto sem elementos. Pode-se criar uma família de janela que contenha apenas o elemento de abertura (Opening). "
        es: "Elemento de iluminación natural tipo abertura sin elementos. Se puede crear una familia de ventana que contenga apenas el elemento de abertura (Opening). "
        en: "Ventilation element and open-span lighting without elements. You can create a window family that contains only the Opening element."
      Elementos:
        categoria.revit: "[ OST_Windows : OST_WindowsFrameMullionCut : OST_WindowsFrameMullionProjection : OST_WindowsGlassCut : OST_WindowsGlassProjection : OST_WindowsHiddenLines : OST_WindowsOpeningCut : OST_WindowsOpeningProjection : OST_WindowsSillHeadCut : OST_WindowsSillHeadProjection : OST_MassShade : OST_gbXML_Shade ]"
        classe.ifc: "[ IfcWindow : IfcShadingDevice : IfcShadingDeviceType ]"
      Códigos:
        código.abnt: "[ 3E.20.04.02 ]"

    - Classe: Janela.Fixa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo Janela fixa."
        es: "Elemento de iluminación natural tipo Ventana fija."
        en: "Fixed window type ventilation and lighting element."
      Elementos:
        categoria.revit: "[ OST_Windows : OST_WindowsFrameMullionCut : OST_WindowsFrameMullionProjection : OST_WindowsGlassCut : OST_WindowsGlassProjection : OST_WindowsHiddenLines : OST_WindowsOpeningCut : OST_WindowsOpeningProjection : OST_WindowsSillHeadCut : OST_WindowsSillHeadProjection : OST_MassShade : OST_gbXML_Shade ]"
        classe.ifc: "[ IfcWindow : IfcShadingDevice : IfcShadingDeviceType ]"
      Códigos:
        código.abnt: "[ 3E.20.04.02 ]"

    - Classe: Janela.Batente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo Janela de abrir."
        es: "Elemento de ventilación e iluminación natural tipo Ventana abatibles. Las hojas abren hacia dentro girando desde el marco vertical."
        en: "Ventilation and lighting element type Opener window."
      Elementos:
        categoria.revit: "[ OST_Windows : OST_WindowsFrameMullionCut : OST_WindowsFrameMullionProjection : OST_WindowsGlassCut : OST_WindowsGlassProjection : OST_WindowsHiddenLines : OST_WindowsOpeningCut : OST_WindowsOpeningProjection : OST_WindowsSillHeadCut : OST_WindowsSillHeadProjection : OST_MassShade : OST_gbXML_Shade ]"
        classe.ifc: "[ IfcWindow : IfcShadingDevice : IfcShadingDeviceType ]"
      Códigos:
        código.abnt: "[ 3E.20.04.02 ]"

    - Classe: Janela.Corrediça
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo Janela corrediça."
        es: "Elemento de ventilación e iluminación natural tipo Ventana corrediza. Las hojas corren horizontalmente."
        en: "Ventilation and lighting element type Sliding window."
      Elementos:
        categoria.revit: "[ OST_Windows : OST_WindowsFrameMullionCut : OST_WindowsFrameMullionProjection : OST_WindowsGlassCut : OST_WindowsGlassProjection : OST_WindowsHiddenLines : OST_WindowsOpeningCut : OST_WindowsOpeningProjection : OST_WindowsSillHeadCut : OST_WindowsSillHeadProjection : OST_MassShade : OST_gbXML_Shade ]"
        classe.ifc: "[ IfcWindow : IfcShadingDevice : IfcShadingDeviceType ]"
      Códigos:
        código.abnt: "[ 3E.20.04.02 ]"

    - Classe: Janela.Pivotante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo Janela pivotante. Gira em torno de um eixo vertical deslocado do batente, com pinos fixados na parte superior e inferior da folha."
        es: "Elemento de ventilación e iluminación natural tipo Ventana pivotante. Gira sobre un eje vertical deslocado del marco, con pinos fijados en la parte superior e inferior de la hoja."
        en: "Ventilation and lighting element type Pivot window. It rotates around a vertical axis offset from the stop, with pins attached to the top and bottom of the sheet."
      Elementos:
        categoria.revit: "[ OST_Windows : OST_WindowsFrameMullionCut : OST_WindowsFrameMullionProjection : OST_WindowsGlassCut : OST_WindowsGlassProjection : OST_WindowsHiddenLines : OST_WindowsOpeningCut : OST_WindowsOpeningProjection : OST_WindowsSillHeadCut : OST_WindowsSillHeadProjection : OST_MassShade : OST_gbXML_Shade ]"
        classe.ifc: "[ IfcWindow : IfcShadingDevice : IfcShadingDeviceType ]"
      Códigos:
        código.abnt: "[ 3E.20.04.02 ]"

    - Classe: Janela.Guilhotina
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo Janela guilhotina."
        es: "Elemento de ventilación e iluminación natural tipo Ventana guillotina. Las hojas deslizan verticalmente."
        en: "Guillotine window type ventilation and lighting element."
      Elementos:
        categoria.revit: "[ OST_Windows : OST_WindowsFrameMullionCut : OST_WindowsFrameMullionProjection : OST_WindowsGlassCut : OST_WindowsGlassProjection : OST_WindowsHiddenLines : OST_WindowsOpeningCut : OST_WindowsOpeningProjection : OST_WindowsSillHeadCut : OST_WindowsSillHeadProjection : OST_MassShade : OST_gbXML_Shade ]"
        classe.ifc: "[ IfcWindow : IfcShadingDevice : IfcShadingDeviceType ]"
      Códigos:
        código.abnt: "[ 3E.20.04.02 ]"

    - Classe: Janela.MaximAr
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo Janela tipo Maxim-Ar. A folha inclina para o lado externo mediante braços articulados laterais."
        es: "Elemento de ventilación e iluminación natural tipo Ventana Maxim-Air. La hoja inclina para el lado externo mediante brazos articulados laterales."
        en: "Maxim-Air type Window type ventilation and lighting element. The leaf slopes outwards by means of lateral articulated arms."
      Elementos:
        categoria.revit: "[ OST_Windows : OST_WindowsFrameMullionCut : OST_WindowsFrameMullionProjection : OST_WindowsGlassCut : OST_WindowsGlassProjection : OST_WindowsHiddenLines : OST_WindowsOpeningCut : OST_WindowsOpeningProjection : OST_WindowsSillHeadCut : OST_WindowsSillHeadProjection : OST_MassShade : OST_gbXML_Shade ]"
        classe.ifc: "[ IfcWindow : IfcShadingDevice : IfcShadingDeviceType ]"
      Códigos:
        código.abnt: "[ 3E.20.04.02 ]"

    - Classe: Janela.Basculante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo Janela basculante. A folha abre metade para o lado interior e metade para o exterior."
        es: "Elemento de ventilación e iluminación natural tipo Ventana basculante. La hoja articula desde el medio marco 50% hacia el lado interior y 50% hacia el exterior."
        en: "Ventilation and lighting element type Tilting window. The leaf opens half to the inside and half to the outside."
      Elementos:
        categoria.revit: "[ OST_Windows : OST_WindowsFrameMullionCut : OST_WindowsFrameMullionProjection : OST_WindowsGlassCut : OST_WindowsGlassProjection : OST_WindowsHiddenLines : OST_WindowsOpeningCut : OST_WindowsOpeningProjection : OST_WindowsSillHeadCut : OST_WindowsSillHeadProjection : OST_MassShade : OST_gbXML_Shade ]"
        classe.ifc: "[ IfcWindow : IfcShadingDevice : IfcShadingDeviceType ]"
      Códigos:
        código.abnt: "[ 3E.20.04.02 ]"

    - Classe: Janela.Oscilobatente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo Janela oscilobatente inclina sua parte superior para o interior do ambiente. "
        es: "Elemento de ventilación e iluminación natural tipo Ventana oscilobatiente inclina su parte superior hacia adentro del ambiente. "
        en: "Ventilation and lighting element type Oscillobar window tilts its upper part to the interior of the room."
      Elementos:
        categoria.revit: "[ OST_Windows : OST_WindowsFrameMullionCut : OST_WindowsFrameMullionProjection : OST_WindowsGlassCut : OST_WindowsGlassProjection : OST_WindowsHiddenLines : OST_WindowsOpeningCut : OST_WindowsOpeningProjection : OST_WindowsSillHeadCut : OST_WindowsSillHeadProjection : OST_MassShade : OST_gbXML_Shade ]"
        classe.ifc: "[ IfcWindow : IfcShadingDevice : IfcShadingDeviceType ]"
      Códigos:
        código.abnt: "[ 3E.20.04.02 ]"

    - Classe: Janela.Telescópica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo Janela com trilhos e guias que permitem a movimentação de duas ou mais folhas sobrepostas."
        es: "Elemento de ventilación e iluminación natural tipo Ventana con rieles y guías que permiten el movimiento de dos o más hojas superpuestas."
        en: "Window-type ventilation and lighting element with rails and guides that allow the movement of two or more overlapping leaves."
      Elementos:
        categoria.revit: "[ OST_Windows : OST_WindowsFrameMullionCut : OST_WindowsFrameMullionProjection : OST_WindowsGlassCut : OST_WindowsGlassProjection : OST_WindowsHiddenLines : OST_WindowsOpeningCut : OST_WindowsOpeningProjection : OST_WindowsSillHeadCut : OST_WindowsSillHeadProjection : OST_MassShade : OST_gbXML_Shade ]"
        classe.ifc: "[ IfcWindow : IfcShadingDevice : IfcShadingDeviceType ]"
      Códigos:
        código.abnt: "[ 3E.20.04.02 ]"

    - Classe: Janela.Veneziana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Janelas
      Definição:
        pt: "Janela veneziana tem aletas inclinadas que permitem a ventilação e um pouco de entrada de luz. Permitem arejamento constante."
        es: "Ventana veneciana tiene láminas inclinadas que permiten la ventilación y um poco de entrada de luz. Permitem aireación constante."
        en: "Venetian window has slanted fins that allow ventilation and a little light to enter. They allow constant aeration."
      Elementos:
        categoria.revit: "[ OST_Windows : OST_WindowsFrameMullionCut : OST_WindowsFrameMullionProjection : OST_WindowsGlassCut : OST_WindowsGlassProjection : OST_WindowsHiddenLines : OST_WindowsOpeningCut : OST_WindowsOpeningProjection : OST_WindowsSillHeadCut : OST_WindowsSillHeadProjection : OST_MassShade : OST_gbXML_Shade ]"
        classe.ifc: "[ IfcWindow : IfcShadingDevice : IfcShadingDeviceType ]"
      Códigos:
        código.abnt: "[ 3E.20.04.02 ]"

    - Classe: Janela.Integral
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Janelas
      Definição:
        pt: "Elemento de ventilação e iluminação tipo Janela integral."
        es: "Elemento de ventilación e iluminación natural tipo Ventana Integral de fachada."
        en: "Integral Window type ventilation and lighting element."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcWindow : IfcShadingDevice : IfcShadingDeviceType ]"
      Códigos:
        código.abnt: "[ 3E.20.04.02 ]"

    - Classe: Claraboia.Cúpula
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Claraboias
      Definição:
        pt: "Elemento de ventilação e iluminação posicionado na cobertura tipo cúpula."
        es: "Elemento de ventilación e iluminación posicionado en la cubierta tipo cúpula."
        en: "Ventilation and lighting element positioned on the dome-type roof."
      Elementos:
        categoria.revit: "[ OST_Windows : OST_WindowsFrameMullionCut : OST_WindowsFrameMullionProjection : OST_WindowsGlassCut : OST_WindowsGlassProjection : OST_WindowsHiddenLines : OST_WindowsOpeningCut : OST_WindowsOpeningProjection : OST_WindowsSillHeadCut : OST_WindowsSillHeadProjection : OST_MassShade : OST_gbXML_Shade ]"
        classe.ifc: "[ IfcWindowLIGHTDOME : IfcWindowSKYLIGHT ]"
      Códigos:
        código.abnt: "[ 3E.20.04.08 ]"

    - Classe: Claraboia.Tubular
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Claraboias
      Definição:
        pt: "Elemento de ventilação e iluminação posicionado na cobertura tipo túnel de luz."
        es: "Elemento de ventilación e iluminación posicionado en la cubierta tipo túnel de luz."
        en: "Ventilation and lighting element positioned on the light tunnel roof."
      Elementos:
        categoria.revit: "[ OST_Windows : OST_WindowsFrameMullionCut : OST_WindowsFrameMullionProjection : OST_WindowsGlassCut : OST_WindowsGlassProjection : OST_WindowsHiddenLines : OST_WindowsOpeningCut : OST_WindowsOpeningProjection : OST_WindowsSillHeadCut : OST_WindowsSillHeadProjection : OST_MassShade : OST_gbXML_Shade ]"
        classe.ifc: "[ IfcWindowLIGHTDOME : IfcWindowSKYLIGHT ]"
      Códigos:
        código.abnt: "[ 3E.20.04.08 ]"

    - Classe: Claraboia.Piramidal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Claraboias
      Definição:
        pt: "Elemento de ventilação e iluminação posicionado na cobertura tipo pirâmide."
        es: "Elemento de ventilación e iluminación posicionado en la cubierta tipo piramidal."
        en: "Ventilation and lighting element positioned on the pyramid-type roof."
      Elementos:
        categoria.revit: "[ OST_Windows : OST_WindowsFrameMullionCut : OST_WindowsFrameMullionProjection : OST_WindowsGlassCut : OST_WindowsGlassProjection : OST_WindowsHiddenLines : OST_WindowsOpeningCut : OST_WindowsOpeningProjection : OST_WindowsSillHeadCut : OST_WindowsSillHeadProjection : OST_MassShade : OST_gbXML_Shade ]"
        classe.ifc: "[ IfcWindowLIGHTDOME : IfcWindowSKYLIGHT ]"
      Códigos:
        código.abnt: "[ 3E.20.04.08 ]"

    - Classe: Grelha.Fixa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Grelhas
      Definição:
        pt: "Elemento complementar de porta: Grelha fixa."
        es: "Elemento complementario para puertas: Rejilla de ventilación fija."
        en: "Complementary door element: Fixed grille."
      Elementos:
        categoria.revit: "[ OST_Windows : OST_WindowsFrameMullionCut : OST_WindowsFrameMullionProjection : OST_WindowsGlassCut : OST_WindowsGlassProjection : OST_WindowsHiddenLines : OST_WindowsOpeningCut : OST_WindowsOpeningProjection : OST_WindowsSillHeadCut : OST_WindowsSillHeadProjection : OST_MassShade : OST_gbXML_Shade ]"
        classe.ifc: "[ IfcWindow : IfcShadingDevice : IfcShadingDeviceType ]"
      Códigos:
        código.abnt: "[ 3E.20.04.02 ]"

    - Classe: Grelha.Removível
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Grelhas
      Definição:
        pt: "Elemento complementar de porta: Grelha removível."
        es: "Elemento complementario para puertas: Rejilla de ventilación removible."
        en: "Complementary door element: Removable grille."
      Elementos:
        categoria.revit: "[ OST_Windows : OST_WindowsFrameMullionCut : OST_WindowsFrameMullionProjection : OST_WindowsGlassCut : OST_WindowsGlassProjection : OST_WindowsHiddenLines : OST_WindowsOpeningCut : OST_WindowsOpeningProjection : OST_WindowsSillHeadCut : OST_WindowsSillHeadProjection : OST_MassShade : OST_gbXML_Shade ]"
        classe.ifc: "[ IfcWindow : IfcShadingDevice : IfcShadingDeviceType ]"
      Códigos:
        código.abnt: "[ 3E.20.04.02 ]"

    - Classe: Visor.Fixo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Visores
      Definição:
        pt: "Elemento complementar de porta: Visor fixo."
        es: "Elemento complementario para puertas: Visor fijo."
        en: "Complementary door element: Fixed display."
      Elementos:
        categoria.revit: "[ OST_Windows : OST_WindowsFrameMullionCut : OST_WindowsFrameMullionProjection : OST_WindowsGlassCut : OST_WindowsGlassProjection : OST_WindowsHiddenLines : OST_WindowsOpeningCut : OST_WindowsOpeningProjection : OST_WindowsSillHeadCut : OST_WindowsSillHeadProjection : OST_MassShade : OST_gbXML_Shade ]"
        classe.ifc: "[ IfcWindow : IfcShadingDevice : IfcShadingDeviceType ]"
      Códigos:
        código.abnt: "[ 3E.20.04.02 ]"

    - Classe: Visor.Basculante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Visores
      Definição:
        pt: "Elemento complementar de porta: Visor basculante."
        es: "Elemento complementario para puertas: Visor basculante."
        en: "Complementary door element: Tilting display."
      Elementos:
        categoria.revit: "[ OST_Windows : OST_WindowsFrameMullionCut : OST_WindowsFrameMullionProjection : OST_WindowsGlassCut : OST_WindowsGlassProjection : OST_WindowsHiddenLines : OST_WindowsOpeningCut : OST_WindowsOpeningProjection : OST_WindowsSillHeadCut : OST_WindowsSillHeadProjection : OST_MassShade : OST_gbXML_Shade ]"
        classe.ifc: "[ IfcWindow : IfcShadingDevice : IfcShadingDeviceType ]"
      Códigos:
        código.abnt: "[ 3E.20.04.02 ]"

    - Classe: Visor.Deslizante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Visores
      Definição:
        pt: "Elemento complementar de porta: Visor deslizante."
        es: "Elemento complementario para puertas: Visor deslizante."
        en: "Complementary door element: Sliding display."
      Elementos:
        categoria.revit: "[ OST_Windows : OST_WindowsFrameMullionCut : OST_WindowsFrameMullionProjection : OST_WindowsGlassCut : OST_WindowsGlassProjection : OST_WindowsHiddenLines : OST_WindowsOpeningCut : OST_WindowsOpeningProjection : OST_WindowsSillHeadCut : OST_WindowsSillHeadProjection : OST_MassShade : OST_gbXML_Shade ]"
        classe.ifc: "[ IfcWindow : IfcShadingDevice : IfcShadingDeviceType ]"
      Códigos:
        código.abnt: "[ 3E.20.04.02 ]"

    - Classe: Visor.Blindado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Visores
      Definição:
        pt: "Elemento complementar de porta: Visor blindado para porta blindada."
        es: "Elemento complementario para puertas: Visor blindado para puerta blindada."
        en: "Complementary door element: Shielded sight glass for armored door."
      Elementos:
        categoria.revit: "[ OST_Windows : OST_WindowsFrameMullionCut : OST_WindowsFrameMullionProjection : OST_WindowsGlassCut : OST_WindowsGlassProjection : OST_WindowsHiddenLines : OST_WindowsOpeningCut : OST_WindowsOpeningProjection : OST_WindowsSillHeadCut : OST_WindowsSillHeadProjection : OST_MassShade : OST_gbXML_Shade ]"
        classe.ifc: "[ IfcWindow : IfcShadingDevice : IfcShadingDeviceType ]"
      Códigos:
        código.abnt: "[ 3E.20.04.02 ]"

    - Classe: Porta.Abertura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Portas
      Definição:
        pt: "Abertura tipo portal sem porta, pode ser criada uma familia de porta sem elementos de folha e marco."
        es: "Abertura tipo portal sin porta. Puede ser criada una familia de puerta sin los elementos de hoja y marco."
        en: "Portal type opening without door, a door family can be created without leaf and frame elements."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Porta.Simples
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Portas
      Definição:
        pt: "Porta simples."
        es: "Puerta simple."
        en: "Simple door."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Porta.Dupla
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Portas
      Definição:
        pt: "Porta dupla. Sempre com as folhas do mesmo tamanho."
        es: "Puerta doble. Siempre con hojas de tamanhos iguales."
        en: "Double door. Always with the leaves of the same size."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Porta.Assimétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Portas
      Definição:
        pt: "Porta dupla assimétrica. Por exemple uma folha de 40 cm e outra de 80 cm ."
        es: "Puerta doble asimétrica. Por ejemplo uma hoja de 40 cm y otra de 80 cm ."
        en: "Asymmetrical double door. For example, a 40 cm sheet and an 80 cm sheet."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Porta.Corta.Fogo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Portas
      Definição:
        pt: "Porta corta fogo. Usadas em circulações verticais de escape."
        es: "Puerta cortafuegos. Usadas en circulaciones verticales de escape."
        en: "Fire door. Used in vertical exhaust circulations."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Porta.Veneziana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Portas
      Definição:
        pt: "Porta veneziana tem aletas inclinadas que permitem a ventilação e um pouco de entrada de luz. Permitem arejamento constante."
        es: "Puerta veneciana tiene láminas inclinadas que permiten la ventilación y um poco de entrada de luz. Permitem aireación constante."
        en: "Venetian door has inclined fins that allow ventilation and a little light to enter. They allow constant aeration."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Porta.Corrediça
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Portas
      Definição:
        pt: "Porta corrediça."
        es: "Puerta corrediza."
        en: "Sliding door."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Porta.Pivotante
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Portas
      Definição:
        pt: "Porta pivotante. Gira em torno de um eixo vertical deslocado do batente, com pinos fixados na parte superior e inferior da folha."
        es: "Puerta pivotante. Gira sobre un eje vertical deslocado del marco, con pinos fijados en la parte superior e inferior de la hoja."
        en: "Pivot door. It rotates around a vertical axis offset from the stop, with pins attached to the top and bottom of the sheet."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Porta.Articulada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Portas
      Definição:
        pt: "Porta articulada. Também conhecida como camarão. A articulação é com dobradiças centrais."
        es: "Puerta plegable. También conocida como camarón. La articulación es con bisagras centrales en las hojas."
        en: "Hinged door. Also known as shrimp. The hinge is with central hinges."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Porta.Bandeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Portas
      Definição:
        pt: "Porta bandeira."
        es: "Puerta com bandera superior."
        en: "Flag bearer."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Porta.Giratória
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Portas
      Definição:
        pt: "Porta Giratória."
        es: "Puerta giratoria."
        en: "Revolving Door."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Porta.Frigorífica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Portas
      Definição:
        pt: "Porta frigorífica. Utilizadas em câmaras frias."
        es: "Puerta de frigorífica. Utilizadas en cámaras frigoríficas."
        en: "Refrigerator door. Used in cold chambers."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Porta.Biológica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Portas
      Definição:
        pt: "Porta Biológica. Utilizadas em laboratórios com controle biológico ou salas limpas."
        es: "Puerta biológica. Se utiliza en laboratorios con control biológico o salas blancas."
        en: "Biological Door. Used in laboratories with biological control or clean rooms."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Porta.Blindada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Portas
      Definição:
        pt: "Porta Blindada. Utilizadas em sistemas de segurança ou com blindagem para raios X ou Gamma em ambientes hospitalares."
        es: "Puerta blindada. Se utiliza en sistemas de seguridad o con blindaje de rayos X o gamma en entornos hospitalarios."
        en: "Armored Door. Used in security systems or with X-ray or Gamma shielding in hospital environments."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Porta.Telescópica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Portas
      Definição:
        pt: "Porta com trilhos e guias que permitem a movimentação de duas ou mais folhas sobrepostas."
        es: "Puerta con rieles y guías que permiten el movimiento de dos o más hojas superpuestas."
        en: "Door with rails and guides that allow the movement of two or more overlapping leaves."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Portão.Garagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Portões
      Definição:
        pt: "Portão de Garagem ou Estacionamento."
        es: "Portón de Garage o Estacionamiento."
        en: "Garage Gate or Parking Lot."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Portão.Seccional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Portões
      Definição:
        pt: "Portão Seccional de Fábrica, Galpão industrial ou Estádio."
        es: "Portón Seccional de Fábrica, Galpón industrial o Estadio."
        en: "Factory Sectional Gate, Industrial Shed or Stadium."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Alçapão.Acesso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Alçapões
      Definição:
        pt: "Abertura no teto que permite alcançar instalações elétricas, hidráulicas ou de climatização."
        es: "Abertura en el techo que permite acceder a instalaciones eléctricas, hidráulicas o de climatización."
        en: "Opening in the ceiling that allows electrical, hydraulic or air conditioning installations to be reached."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Alçapão.Emergência
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Alçapões
      Definição:
        pt: "Abertura no teto que permite alcançar uma saída adicional de escape."
        es: "Abertura en el techo que permite llegar a una salida de escape adicional."
        en: "Opening in the roof that allows an additional exhaust outlet to be reached."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: PassT.Farmacéutico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: PassThroughs
      Definição:
        pt: "Compartimento selado para passagem de objetos instalado entre duas salas (por exemplo, uma sala limpa e um laboratório)."
        es: "Compartimento sellado para pasar objetos instalado entre dos salas (por ejemplo, una sala limpia y un laboratorio)."
        en: "Sealed compartment for the passage of objects installed between two rooms (e.g., a clean room and a laboratory)."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: PassT.Biológico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: PassThroughs
      Definição:
        pt: "Compartimento selado para passagem de objetos instalado entre duas salas (por exemplo, uma sala limpa e um laboratório)."
        es: "Compartimento sellado para el paso de objetos instalado entre dos salas (por ejemplo, una sala limpia y un laboratorio)."
        en: "Sealed compartment for the passage of objects installed between two rooms (e.g., a clean room and a laboratory)."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: PassT.Alimentação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: PassThroughs
      Definição:
        pt: "Abertura para passagem de alimentos entre uma cozinha industrial e um restaurante."
        es: "Apertura para que la comida pase entre una cocina industrial y un restaurante."
        en: "Opening for food to pass between an industrial kitchen and a restaurant."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Persiana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Persianas
      Definição:
        pt: "Elemento de sombreamento tipo Persiana com lâminas horizontais ajustáveis para admitir luz e ar."
        es: "Persiana enrollable con lamas horizontales orientables para admitir luz y aire."
        en: "Shutter-type shading element with adjustable horizontal slats to admit light and air."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcShadingDeviceJALOUSIE ]"
      Códigos:
        código.abnt: "[ 3E.20.04 ]"

    - Classe: Persiana.Horizontal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Persianas
      Definição:
        pt: "Elemento de sombreamento tipo persiana interna Horizontal."
        es: "Elemento de protección solar tipo persiana interna horizontal."
        en: "Horizontal internal louver-type shading element."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcShadingDeviceJALOUSIE ]"
      Códigos:
        código.abnt: "[ 3E.20.04 ]"

    - Classe: Persiana.Vertical
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Persianas
      Definição:
        pt: "Elemento de sombreamento tipo persiana interna Vertical."
        es: "Elemento de protección solar tipo persiana interna vertical."
        en: "Vertical internal louver type shading element."
      Elementos:
        categoria.revit: "[ OST_Entourage ]"
        classe.ifc: "[ IfcShadingDeviceJALOUSIE ]"
      Códigos:
        código.abnt: "[ 3E.20.04 ]"

    - Classe: Marquise
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Marquises
      Definição:
        pt: "Elemento de sombreamento tipo Cobertura de lona ou outro material que se estende sobre uma porta, a partir do topo de uma janela."
        es: "Una cubierta de lona u otro material que se extiende sobre una puerta, desde la parte superior de una ventana."
        en: "Shading element type Covering of canvas or other material that extends over a door, from the top of a window."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcShadingDeviceAWNING ]"
      Códigos:
        código.abnt: "[ 3E.20.04 ]"

    - Classe: Brise.Retrátil.Horizontal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Brises
      Definição:
        pt: "Elemento de sombreamento tipo Brise de láminas móveis para bloquear a radiação solar que incide verticalmente, como acontece no hemisfério Sul nas fachadas orientadas ao Norte."
        es: "Brise de lámina móvil para bloquear la radiación solar que incide verticalmente, como ocurre en el hemisferio sur en las fachadas orientadas al Norte."
        en: "Brise-type shading element of movable blades to block solar radiation that falls vertically, as happens in the Southern Hemisphere on north-facing facades."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcShadingDeviceSHUTTER ]"
      Códigos:
        código.abnt: "[ 3E.20.04 ]"

    - Classe: Brise.Retratil.Vertical
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Brises
      Definição:
        pt: "Elemento de sombreamento tipo Brise de láminas móveis para bloquear a radiação solar que incide lateralmente, como acontece no hemisfério Sul em fachadas orientadas ao Leste - Oeste."
        es: "Brise de lámina móvil para bloquear la radiación solar que incide lateralmente, como ocurre en el hemisferio sur en las fachadas orientadas Este-Oeste."
        en: "Brise-type shading element of movable blades to block solar radiation that falls laterally, as happens in the Southern Hemisphere on East-West oriented facades."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcShadingDeviceSHUTTER ]"
      Códigos:
        código.abnt: "[ 3E.20.04 ]"

    - Classe: Brise.Fixo.Horizontal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Brises
      Definição:
        pt: "Elemento de sombreamento tipo Brise de láminas fixas para bloquear a radiação solar que incide verticalmente, como acontece no hemisfério Sul nas fachadas orientadas ao Norte."
        es: "Brise de lámina fija bloquear la radiación solar que incide verticalmente, como ocurre en el hemisferio sur en las fachadas orientadas al Norte."
        en: "Brise-type shading element of fixed blades to block solar radiation that falls vertically, as happens in the Southern hemisphere on north-facing facades."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcShadingDeviceSHUTTER ]"
      Códigos:
        código.abnt: "[ 3E.20.04 ]"

    - Classe: Brise.Fixo.Vertical
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Brises
      Definição:
        pt: "Elemento de sombreamento tipo Brise de láminas fixas para bloquear a radiação solar que incide lateralmente, como acontece no hemisfério Sul em fachadas orientadas ao Leste - Oeste."
        es: "Brise de lámina fija para bloquear la radiación solar que incide lateralmente, como ocurre en el hemisferio sur en fachadas orientadas Este-Oeste."
        en: "Brise-like shading element of fixed blades to block solar radiation that falls laterally, as happens in the Southern Hemisphere on East-West oriented facades."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcShadingDeviceSHUTTER ]"
      Códigos:
        código.abnt: "[ 3E.20.04 ]"

    - Classe: Brise.Perfurado.Horizontal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Brises
      Definição:
        pt: "Elemento de sombreamento tipo Brise de placas perfuradas fixas para bloquear a radiação solar que incide verticalmente, como acontece no hemisfério Sul nas fachadas orientadas ao Norte."
        es: "Brise con placas perforadas fijas para bloquear la radiación solar que incide verticalmente, como ocurre en el hemisferio sur en las fachadas orientadas al Norte."
        en: "Brise-type shading element of fixed perforated plates to block solar radiation that falls vertically, as happens in the Southern hemisphere on north-facing facades."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcShadingDeviceSHUTTER ]"
      Códigos:
        código.abnt: "[ 3E.20.04 ]"

    - Classe: Brise.Perfurado.Vertical
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Brises
      Definição:
        pt: "Elemento de sombreamento tipo Brise de placas perfuradas fixas para bloquear a radiação solar que incide lateralmente, como acontece no hemisfério Sul em fachadas orientadas ao Leste - Oeste."
        es: "Brise con placas perforadas fijas para bloquear la radiación solar que incide lateralmente, como ocurre en el hemisferio sur en fachadas orientadas al Este - Oeste."
        en: "Brise-type shading element of fixed perforated plates to block solar radiation that falls laterally, as happens in the Southern Hemisphere on East-West oriented facades."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcShadingDeviceSHUTTER ]"
      Códigos:
        código.abnt: "[ 3E.20.04 ]"

    - Classe: Brise.Veneziana
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Esquadrias
        Niv4: Brises
      Definição:
        pt: "Elemento de sombreamento tipo Dispositivo mecânico que limita a passagem de luz."
        es: "Dispositivo mecánico que limita el paso de la luz."
        en: "Shading element type Mechanical device that limits the passage of light."
      Elementos:
        categoria.revit: "[ OST_Curtain_Systems : OST_CurtainWallPanels : OST_CurtainWallMullions ]"
        classe.ifc: "[ IfcShadingDeviceSHUTTER ]"
      Códigos:
        código.abnt: "[ 3E.20.04 ]"

    - Classe: Shaft.Inespecífico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Passagens
        Niv4: Shafts
      Definição:
        pt: "Abertura inespecífica."
        es: "Abertura inespecífica."
        en: "Non-specific aperture."
      Elementos:
        categoria.revit: "[ OST_IOSOpening ]"
        classe.ifc: "[ IfcOpeningElement ]"
      Códigos:
        código.abnt: "[ 3E.20 ]"

    - Classe: Shaft.Laje
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Passagens
        Niv4: Shafts
      Definição:
        pt: "Abertura numa laje."
        es: "Abertura en uma losa."
        en: "Opening in a slab."
      Elementos:
        categoria.revit: "[ OST_IOSOpening ]"
        classe.ifc: "[ IfcOpeningElementOPENING ]"
      Códigos:
        código.abnt: "[ 3E.20 ]"

    - Classe: Shaft.Instalação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Passagens
        Niv4: Shafts
      Definição:
        pt: "Passagens verticais tipo shaft para todas as instalações."
        es: "Pasaje vertical tipo shaft exclusivas para todas las instalaciones."
        en: "Vertical shaft passages for all installations."
      Elementos:
        categoria.revit: "[ OST_ShaftOpening ]"
        classe.ifc: "[ IfcOpeningElementOPENING ]"
      Códigos:
        código.abnt: "[ 3E.20 ]"

    - Classe: Shaft.Elétrica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Passagens
        Niv4: Shafts
      Definição:
        pt: "Passagens verticais tipo shaft exclusivas para instalações elétricas."
        es: "Pasaje vertical tipo shaft exclusivas para instalaciones eléctricas."
        en: "Shaft-type vertical passages exclusive for electrical installations."
      Elementos:
        categoria.revit: "[ OST_ShaftOpening ]"
        classe.ifc: "[ IfcOpeningElementOPENING ]"
      Códigos:
        código.abnt: "[ 3E.20 ]"

    - Classe: Shaft.Hidráulico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Passagens
        Niv4: Shafts
      Definição:
        pt: "Passagens verticais tipo shaft exclusivas para instalações hidráulicas."
        es: "Pasaje vertical tipo shaft exclusivas para instalaciones hidráulicas."
        en: "Shaft-type vertical passages exclusively for hydraulic installations."
      Elementos:
        categoria.revit: "[ OST_ShaftOpening ]"
        classe.ifc: "[ IfcOpeningElementOPENING ]"
      Códigos:
        código.abnt: "[ 3E.20 ]"

    - Classe: Shaft.AVAC
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Passagens
        Niv4: Shafts
      Definição:
        pt: "Passagens verticais tipo shaft exclusivas para instalações de AVAC"
        es: "Pasaje vertical tipo shaft exclusivas para instalaciones de AVAC."
        en: "Shaft vertical passages unique to HVAC installations"
      Elementos:
        categoria.revit: "[ OST_ShaftOpening ]"
        classe.ifc: "[ IfcOpeningElementOPENING ]"
      Códigos:
        código.abnt: "[ 3E.20 ]"

    - Classe: Shaft.Lógico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Passagens
        Niv4: Shafts
      Definição:
        pt: "Passagens verticais tipo shaft exclusivas para instalações de rede de dados."
        es: "Pasaje vertical tipo shaft exclusivas para instalaciones de rede de datos."
        en: "Unique shaft vertical passages for data network installations."
      Elementos:
        categoria.revit: "[ OST_ShaftOpening ]"
        classe.ifc: "[ IfcOpeningElementOPENING ]"
      Códigos:
        código.abnt: "[ 3E.20 ]"

    - Classe: Peça.Sanitária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Terminal sanitário é um aparelho fixo ou terminal geralmente abastecido com água e usado para beber."
        es: "Terminal sanitario es un aparato fijo o terminal que generalmente se suministra con agua y se utiliza para beber."
        en: "Sanitary terminal is a fixed appliance or terminal usually supplied with water and used for drinking."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminal ]"
      Códigos:
        código.abnt: "[ 3E.38.16 ]"

    - Classe: Banheira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Aparelho sanitário para imersão do corpo humano ou partes dele."
        es: "Aparatos sanitarios para la inmersión del cuerpo humano o partes del mismo."
        en: "Sanitary apparatus for immersion of the human body or parts of it."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminalBATH ]"
      Códigos:
        código.abnt: "[ 3E.38.16 ]"

    - Classe: Bebedouro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Terminal sanitário que fornece um jato de água de baixa pressão para uma finalidade específica."
        es: "Terminal sanitaria que proporciona un chorro de agua a baja presión para un fin específico."
        en: "Sanitary terminal that provides a low-pressure jet of water for a specific purpose."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminalSANITARYFOUNTAIN ]"
      Códigos:
        código.abnt: "[ 3E.38.16 ]"

    - Classe: Bidet
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Aparelho de águas residuais para lavar os órgãos excretores enquanto está sentado montado na bacia sanitária."
        es: "Aparato de aguas residuales para enjuagar los órganos excretores mientras se está sentado, montado en el inodoro."
        en: "Wastewater apparatus for flushing excretory organs while seated mounted on the toilet."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminalBIDET ]"
      Códigos:
        código.abnt: "[ 3E.38.16 ]"

    - Classe: Chuveiro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Instalação ou aparelho de águas residuais que emite um jato de água para lavar o corpo humano."
        es: "Una instalación o aparato de aguas residuales que emite un chorro de agua para lavar el cuerpo humano."
        en: "A wastewater facility or appliance that emits a jet of water to wash the human body."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminalSHOWER ]"
      Códigos:
        código.abnt: "[ 3E.38.16 ]"

    - Classe: Lavatório
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Aparelho de águas residuais para lavar as partes superiores do corpo."
        es: "Aparato de aguas residuales para lavar las partes superiores del cuerpo."
        en: "Wastewater apparatus for washing the upper parts of the body."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminalWASHHANDBASIN ]"
      Códigos:
        código.abnt: "[ 3E.38.16 ]"

    - Classe: Mictório
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Aparelho de solo que recebe a urina e a direciona para uma saída de resíduos."
        es: "Aparato de tierra que recibe la orina y la dirige a una salida de desechos."
        en: "Ground apparatus that receives urine and directs it to a waste outlet."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminalURINAL ]"
      Códigos:
        código.abnt: "[ 3E.38.16 ]"

    - Classe: Pia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Aparelho de águas residuais para recebimento, retenção ou eliminação de aparelhos domésticos, culinários, laboratoriais."
        es: "Aparatos para aguas residuales para recibir, retener o eliminar aparatos domésticos, culinarios, de laboratorio."
        en: "Wastewater apparatus for receiving, retaining or disposing of domestic, culinary, laboratory appliances."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminalSINK ]"
      Códigos:
        código.abnt: "[ 3E.38.16 ]"

    - Classe: Vaso.Sanitário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Aparelho de solo para eliminação de excrementos."
        es: "Aparato de suelo para la eliminación de excrementos."
        en: "Soil apparatus for excrement disposal."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminalTOILETPAN ]"
      Códigos:
        código.abnt: "[ 3E.38.16 ]"

    - Classe: Vaso.Sanitário.Assento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Assento articulado obsoleto que se encaixa no topo de uma panela de vaso sanitário (wc)."
        es: "Asiento abatible obsoleto que se coloca encima de una bandeja de inodoro (inodoro)."
        en: "Obsolete hinged seat that fits on top of a toilet pan (toilet)."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminalWCSEAT ]"
      Códigos:
        código.abnt: "[ 3E.38.16 ]"

    - Classe: Vaso.Sanitário.Caixa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Sanitários
        Niv4: De.Banheiros
      Definição:
        pt: "Unidade de armazenamento de água conectada a um terminal sanitário equipado com um dispositivo, operado automaticamente."
        es: "Unidad de almacenamiento de agua conectada a una terminal sanitaria equipada con un dispositivo, operada automáticamente."
        en: "Water storage unit connected to a sanitary terminal equipped with a device, operated automatically."
      Elementos:
        categoria.revit: "[ OST_PlumbingFixtures : OST_PlumbingEquipment ]"
        classe.ifc: "[ IfcSanitaryTerminalCISTERN ]"
      Códigos:
        código.abnt: "[ 3E.38.16 ]"

    - Classe: Dispositivo.Médico
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Saúde
        Niv4: Aparelho.Saúde
      Definição:
        pt: "Dispositivo médico está ligado a sistema de tubulação médica e opera sobre gases medicinais."
        es: "El dispositivo médico está conectado al sistema de tuberías médicas y funciona con gases medicinales."
        en: "Medical device is connected to medical piping system and operates on medical gases."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment ]"
        classe.ifc: "[ IfcMedicalDevice ]"
      Códigos:
        código.abnt: "[ 3E.54.04 ]"

    - Classe: Ar.Medicinal.Estação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Saúde
        Niv4: Aparelho.Saúde
      Definição:
        pt: "Dispositivo que proporciona ar médico purificado, composto por um compressor aéreo."
        es: "Dispositivo que proporciona aire medicinal purificado, compuesto por un compresor aéreo."
        en: "Device that provides purified medical air, consisting of an overhead compressor."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment ]"
        classe.ifc: "[ IfcMedicalDeviceAIRSTATION ]"
      Códigos:
        código.abnt: "[ 3E.54.04 ]"

    - Classe: Ar.Medicinal.Alimentador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Saúde
        Niv4: Aparelho.Saúde
      Definição:
        pt: "Dispositivo que alimenta um gerador de oxigênio, composto por um compressor de ar, linha de tratamento de ar."
        es: "Dispositivo que alimenta un generador de oxígeno, que consta de un compresor de aire, línea de tratamiento de aire."
        en: "Device that powers an oxygen generator, consisting of an air compressor, air handling line."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment ]"
        classe.ifc: "[ IfcMedicalDeviceFEEDAIRUNIT ]"
      Códigos:
        código.abnt: "[ 3E.54.04 ]"

    - Classe: Vácuo.Medicinal.Estação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Saúde
        Niv4: Aparelho.Saúde
      Definição:
        pt: "Dispositivo que fornece sucção, composto por uma bomba de vácuo e linha de filtração bacteriana."
        es: "Dispositivo que proporciona succión, compuesto por una bomba de vacío y una línea de filtración bacteriana."
        en: "Device that provides suction, consisting of a vacuum pump and bacterial filtration line."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment ]"
        classe.ifc: "[ IfcMedicalDeviceVACUUMSTATION ]"
      Códigos:
        código.abnt: "[ 3E.54.04 ]"

    - Classe: Oxigênio.Gerador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Saúde
        Niv4: Aparelho.Saúde
      Definição:
        pt: "Dispositivo que gera oxigênio do ar."
        es: "Un dispositivo que genera oxígeno a partir del aire."
        en: "A device that generates oxygen from the air."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment ]"
        classe.ifc: "[ IfcMedicalDeviceOXYGENGENERATOR ]"
      Códigos:
        código.abnt: "[ 3E.54.04 ]"

    - Classe: Oxigênio.Usina
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Saúde
        Niv4: Aparelho.Saúde
      Definição:
        pt: "Dispositivo que combina uma unidade de ar de alimentação, gerador de oxigênio e backup de cilindros."
        es: "Dispositivo que combina una unidad de suministro de aire, un generador de oxígeno y cilindros de respaldo."
        en: "Device that combines a supply air unit, oxygen generator and backup cylinders."
      Elementos:
        categoria.revit: "[ OST_MedicalEquipment ]"
        classe.ifc: "[ IfcMedicalDeviceOXYGENPLANT ]"
      Códigos:
        código.abnt: "[ 3E.54.04 ]"

    - Classe: Chamada.Enfermagem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Saúde
        Niv4: Aparelho.Saúde
      Definição:
        pt: "Dispositivo para chamar à enfermagem."
        es: "Dispositivo para llamar a la enfermería."
        en: "Device to call nursing."
      Elementos:
        categoria.revit: "[ OST_NurseCallDevices ]"
        classe.ifc: "[ IfcDistributionSystemTELEPHONE ]"
      Códigos:
        código.abnt: "[ 3E.34.02 ]"

    - Classe: Móvel.Sistema
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Composto
      Definição:
        pt: "Móveis definem móveis completos, como mesa, escrivaninha, cadeira ou armário."
        es: "Muebles completos, como una mesa, un escritorio, una silla o un armario."
        en: "Furniture defines complete furniture, such as a table, desk, chair, or cabinet."
      Elementos:
        categoria.revit: "[ OST_FurnitureSystems ]"
        classe.ifc: "[ IfcSystemFurnitureElement ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Móvel.Sistema.Elemento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Composto
      Definição:
        pt: "Elemento de mobiliário do sistema define componentes de móveis modulares que não são colocados diretamente."
        es: "El sistema de elementos de mobiliario define los componentes de los muebles modulares que no se colocan directamente."
        en: "Furniture element system defines modular furniture components that are not placed directly."
      Elementos:
        categoria.revit: "[ OST_FurnitureSystems ]"
        classe.ifc: "[ IfcSystemFurnitureElement ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Móvel.Sistema.Painel
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Composto
      Definição:
        pt: "Painel vertical usado para dividir espaços de trabalho."
        es: "Panel vertical utilizado para dividir espacios de trabajo."
        en: "Vertical panel used to divide workspaces."
      Elementos:
        categoria.revit: "[ OST_FurnitureSystems ]"
        classe.ifc: "[ IfcSystemFurnitureElementPANEL ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Móvel.Sistema.Modulo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Composto
      Definição:
        pt: "Subrack é parte do gabinete técnico que é usado para armazenar e montar subunidades elétricas conectáveis."
        es: "Forma parte del armario técnico que se utiliza para almacenar y montar subunidades eléctricas enchufables."
        en: "Subrack is a part of the technical cabinet that is used to store and assemble pluggable electrical subunits."
      Elementos:
        categoria.revit: "[ OST_FurnitureSystems ]"
        classe.ifc: "[ IfcSystemFurnitureElementSUBRACK ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Móvel.Sistema.Tampo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Composto
      Definição:
        pt: "Bancada da estação de trabalho."
        es: "Banco de trabajo de la estación de trabajo."
        en: "Workstation workbench."
      Elementos:
        categoria.revit: "[ OST_FurnitureSystems ]"
        classe.ifc: "[ IfcSystemFurnitureElementWORKSURFACE ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Móvel
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Residenciais
      Definição:
        pt: "Móveis definem móveis completos, como mesa, escrivaninha, cadeira ou armário."
        es: "Los muebles definen muebles completos, como una mesa, un escritorio, una silla o un armario."
        en: "Furniture defines complete furniture, such as a table, desk, chair, or cabinet."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurniture ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Cama.Solteirx
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Residenciais
      Definição:
        pt: "Cama padrão de uma pessoa."
        es: "Cama estándar para una persona."
        en: "Standard one person bed."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureBED ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Cama.Viuvx
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Residenciais
      Definição:
        pt: "Cama larga para uma pessoa."
        es: "Cama grande para una persona."
        en: "Large bed for one person."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureBED ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Cama.Casal
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Residenciais
      Definição:
        pt: "Cama padrão para casal."
        es: "Cama estándar para una pareja."
        en: "Standard bed for double."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureBED ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Cama.Queen
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Residenciais
      Definição:
        pt: "Cama ampla para casal."
        es: "Cama grande para una pareja."
        en: "Large bed for double."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureBED ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Cama.King
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Residenciais
      Definição:
        pt: "Cama muito ampla para casal."
        es: "Cama muy grande para una pareja."
        en: "Very large bed for a couple."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureBED ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Cadeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Residenciais
      Definição:
        pt: "Móveis para sentar uma única pessoa."
        es: "Muebles para sentar a una sola persona."
        en: "Furniture to seat a single person."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureCHAIR ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Escribania
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Residenciais
      Definição:
        pt: "Móveis com bancada e gavetas opcionais para uma única pessoa."
        es: "Muebles con encimera y cajones opcionales para una sola persona."
        en: "Furniture with countertop and optional drawers for a single person."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureDESK ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Poltrona
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Residenciais
      Definição:
        pt: "Móveis para que se sente com conforto uma pessoa."
        es: "Muebles para que la persona se sienta cómoda."
        en: "Furniture so that a person sits comfortably."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureSOFA ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Sofá.2.Lugares
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Residenciais
      Definição:
        pt: "Móveis para que se sentem com conforto duas pessoas."
        es: "Muebles para que dos personas puedan sentarse cómodamente."
        en: "Furniture so that two people sit comfortably."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureSOFA ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Sofá.3.Lugares
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Residenciais
      Definição:
        pt: "Móveis para que se sentem com conforto três pessoas."
        es: "Mobiliario para que tres personas puedan sentarse cómodamente."
        en: "Furniture so that three people sit comfortably."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureSOFA ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Mesa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Residenciais
      Definição:
        pt: "Móveis com bancada para várias pessoas."
        es: "Muebles con encimeras para varias personas."
        en: "Furniture with countertop for several people."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureTABLE ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Armário.de.Livros
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Residenciais
      Definição:
        pt: "Armário aberto para guardar livros."
        es: "Armario abierto para guardar libros."
        en: "Open cabinet for storing books."
      Elementos:
        categoria.revit: "[ OST_Casework ]"
        classe.ifc: "[ IfcFurnitureFILECABINET ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Armário.de.Ferramentas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Residenciais
      Definição:
        pt: "Armário técnico é uma peça de mobiliário para segurar, exibir e proteger aparelhos técnicos."
        es: "Un armario técnico es un mobiliario utilizado para contener, exhibir y proteger dispositivos técnicos."
        en: "Technical cabinet is a piece of furniture to hold, display and protect technical appliances."
      Elementos:
        categoria.revit: "[ OST_Casework ]"
        classe.ifc: "[ IfcFurnitureTECHNICALCABINET ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Armário.de.Roupas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Residenciais
      Definição:
        pt: "Armário com gavetas deslizantes e espaços para pendurar cabides de guardar roupas."
        es: "Armario con cajones correderos y espacios para colgar perchas de ropa."
        en: "Closet with sliding drawers and spaces to hang clothes hangers."
      Elementos:
        categoria.revit: "[ OST_Casework ]"
        classe.ifc: "[ IfcFurnitureFILECABINET ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Armário.de.Cozinha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Residenciais
      Definição:
        pt: "Armário para elementos de cozinha, pode ser alto ou baixo bancada."
        es: "El armario para elementos de cocina puede ser de encimera alta o baja."
        en: "Cabinet for kitchen elements, can be high or low countertop."
      Elementos:
        categoria.revit: "[ OST_Casework ]"
        classe.ifc: "[ IfcFurnitureTECHNICALCABINET ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Prateleira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Residenciais
      Definição:
        pt: "Móveis para guardar livros ou outros itens."
        es: "Mobiliario para guardar libros u otros objetos."
        en: "Furniture to store books or other items."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureSHELF ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Cadeira.Aula
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Ensino
      Definição:
        pt: "Cadeira para sala de aula."
        es: "Silla de aula."
        en: "Chair for classroom."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureCHAIR ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Mesa.Desenho
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Ensino
      Definição:
        pt: "Mesa para desenho."
        es: "Mesa de dibujo."
        en: "Drawing table."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureDESK ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Mesa.Computador
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Ensino
      Definição:
        pt: "Mesa para computadora."
        es: "Mesa para computador."
        en: "Computer table."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureTABLE ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Armário.Modelos
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Ensino
      Definição:
        pt: "Armário para modelos."
        es: "Armário para modelos."
        en: "Cabinet for models."
      Elementos:
        categoria.revit: "[ OST_Casework ]"
        classe.ifc: "[ IfcFurnitureFILECABINET ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Armário.Livros
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Ensino
      Definição:
        pt: "Armário para libros."
        es: "Armário para libros."
        en: "Cabinet for books."
      Elementos:
        categoria.revit: "[ OST_Casework ]"
        classe.ifc: "[ IfcFurnitureTECHNICALCABINET ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Prateleira.Livros
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Ensino
      Definição:
        pt: "Prateleira para libros."
        es: "Estante para libros."
        en: "Shelf for books."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureSHELF ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Cama.Hospitalar
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Hospitalar
      Definição:
        pt: "Cama hospitalar."
        es: "Cama hospitalar."
        en: "Hospital bed."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureBED ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Maca
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Hospitalar
      Definição:
        pt: "Maca hospitalar."
        es: "Camilla hospitalar."
        en: "Hospital stretcher."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureBED ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Cadeira.Paciente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Hospitalar
      Definição:
        pt: "Cadeira de paciente."
        es: "Silla para paciente."
        en: "Patient chair."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureCHAIR ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Poltrona.Paciente
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Hospitalar
      Definição:
        pt: "Poltrona de paciente."
        es: "Poltrona para paciente."
        en: "Patient armchair."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureSOFA ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Mesa.Atendimento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Hospitalar
      Definição:
        pt: "Mesa para atendimento."
        es: "Mesa para atendimiento."
        en: "Service table."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureTABLE ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Armário.de.Roupa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Hospitalar
      Definição:
        pt: "Armário de roupa."
        es: "Armario de ropa."
        en: "Clothes closet."
      Elementos:
        categoria.revit: "[ OST_Casework ]"
        classe.ifc: "[ IfcFurnitureFILECABINET ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Armário.de.Medicinas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Hospitalar
      Definição:
        pt: "Armário para medicinas."
        es: "Armario para remedios."
        en: "Medicine cabinet."
      Elementos:
        categoria.revit: "[ OST_Casework ]"
        classe.ifc: "[ IfcFurnitureTECHNICALCABINET ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Prateleira.Medicinas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Arquitetônicos
        Niv3: Elementos.de.Mobiliário
        Niv4: Mob.Hospitalar
      Definição:
        pt: "Prateleira para medicinas."
        es: "Mueble para guardar libros u otros artículos."
        en: "Medicine shelf."
      Elementos:
        categoria.revit: "[ OST_Furniture ]"
        classe.ifc: "[ IfcFurnitureSHELF ]"
      Códigos:
        código.abnt: "[ 3E.56.04 ]"

    - Classe: Edificação
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Elementos.Projetados
        Niv4: Classes.Projetuais
      Definição:
        pt: "Projeto de Edifício."
        es: "Diseño de edificios."
        en: "Building Design."
      Elementos:
        categoria.revit: "[ OST_Mass ]"
        classe.ifc: "[ IfcBuildingElementProxy ]"

    - Classe: Cobertura
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Elementos.Projetados
        Niv4: Classes.Projetuais
      Definição:
        pt: "Projeto de Telhado."
        es: "Diseño de tejado."
        en: "Roof Design."
      Elementos:
        categoria.revit: "[ OST_Roofs ]"
        classe.ifc: "[ IfcRoof ]"
      Códigos:
        código.abnt: "[ 3E.14.04.02 ]"

    - Classe: Forro
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Elementos.Projetados
        Niv4: Classes.Projetuais
      Definição:
        pt: "Projeto de Forros."
        es: "Diseño de techos."
        en: "Ceiling Design."
      Elementos:
        categoria.revit: "[ OST_Ceilings ]"
        classe.ifc: "[ IfcCoveringCEILING ]"
      Códigos:
        código.abnt: "[ 3E.16.04 ]"

    - Classe: Parede
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Elementos.Projetados
        Niv4: Classes.Projetuais
      Definição:
        pt: "Projeto de Paredes."
        es: "Diseño de muros."
        en: "Wall Design."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Piso
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Elementos.Projetados
        Niv4: Classes.Projetuais
      Definição:
        pt: "Projeto de Pisos."
        es: "Diseño de suelos."
        en: "Flooring Design."
      Elementos:
        categoria.revit: "[ OST_Floors ]"
        classe.ifc: "[ IfcCoveringFLOORING ]"
      Códigos:
        código.abnt: "[ 3E.16.02 ]"

    - Classe: Circulação
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Elementos.Projetados
        Niv4: Classes.Projetuais
      Definição:
        pt: "Projetado Circulação."
        es: "Circulación diseñada."
        en: "Designed circulation."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Acesso
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Elementos.Projetados
        Niv4: Classes.Projetuais
      Definição:
        pt: "Projeto de Acesso."
        es: "Proyecto de Acceso."
        en: "Access Project."
      Elementos:
        categoria.revit: "[ OST_Doors ]"
        classe.ifc: "[ IfcDoor ]"
      Códigos:
        código.abnt: "[ 3E.20.02.02 ]"

    - Classe: Layout.Espacial
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Elementos.Projetados
        Niv4: Classes.Projetuais
      Definição:
        pt: "Projeto de Layout."
        es: "Proyecto de maquetación."
        en: "Layout Design."
      Elementos:
        categoria.revit: "[ OST_Walls ]"
        classe.ifc: "[ IfcWall ]"
      Códigos:
        código.abnt: "[ 3E.14.02 ]"

    - Classe: Acabamento
      Hierarquia:
        Niv1: Projeto
        Niv2: De.Arquitetura
        Niv3: Elementos.Projetados
        Niv4: Classes.Projetuais
      Definição:
        pt: "Projeto de Acabamento."
        es: "Diseño de acabado."
        en: "Finishing Project."
      Elementos:
        categoria.revit: "[ OST_Parts : OST_FloorsFinish1 : OST_FloorsFinish2 : OST_WallsFinish1 : OST_WallsFinish2 : OST_CeilingsFinish1 : OST_CeilingsFinish2 ]"
        classe.ifc: "[ IfcCovering ]"
      Códigos:
        código.abnt: "[ 3E.16.04 ]"

  Individuos:
    - Indivíduo:
        nome: BR_NACIONAL
        classe: De.Especificação.BR
        Fatos:
          descrição: "Conteiner principal da Especificação mínima de requisitos BIM para projetos da administração publica (Em desenvolvimento)."

    - Indivíduo:
        nome: COLA.01
        classe: Colante
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Cola para assentar tacos de madeira."

    - Indivíduo:
        nome: ARGAM.1.2.8
        classe: Assentamento
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Argamassa assentamento com traço '1-2-8'."
          quem.fabrica: "Em obra"

    - Indivíduo:
        nome: ARGAM.1.2
        classe: Chapisco
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Argamassa de chapisco impermeabilizante com traço '1-2'."
          quem.fabrica: "Em obra"

    - Indivíduo:
        nome: ARGAM.1.4
        classe: Chapisco
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Argamassa de chapisco com traço '1-4'."
          quem.fabrica: "Em obra"

    - Indivíduo:
        nome: ARGAM.1.1.6
        classe: Emboço
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Argamassa para emboços com traço '1-1-6'."
          quem.fabrica: "Em obra"

    - Indivíduo:
        nome: ARGAM.1.3
        classe: Reboco
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Argamassa para reboco com traço '1-3'."
          quem.fabrica: "Em obra"

    - Indivíduo:
        nome: ARGAM.1.02.6
        classe: Contrapiso
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Argamassa para contrapiso com traço '1-0,25-6'. Norma NBR 13753:1996 (5.5.2)."
          quem.fabrica: "-"

    - Indivíduo:
        nome: ARGAM.1.6
        classe: Contrapiso
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Argamassa de regularização com traço '1-6'. Norma NBR 13753:1996 (5.5.3)."
          quem.fabrica: "-"

    - Indivíduo:
        nome: ARGAM.AC.I
        classe: Colante
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Argamassa industrializada para colar cerâmicas em ambientes internos."
          quem.fabrica: "Quartzolit SG"

    - Indivíduo:
        nome: ARGAM.AC.II
        classe: Colante
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Argamassa industrializada para colar cerâmicas em ambientes internos e externos ou com temperaturas elevadas e maior umidade."
          quem.fabrica: "Quartzolit SG"

    - Indivíduo:
        nome: ARGAM.AC.III
        classe: Colante
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Argamassa industrializada para colar cerâmicas em ambientes de trafego intenso, saunas, piscinas de água quente e placas maiores de 60x60cm."
          quem.fabrica: "Quartzolit SG"

    - Indivíduo:
        nome: ARGAM.AC.IIIE
        classe: Colante
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Argamassa industrializada para colar cerâmicas de  grandes formatos ou fachadas. Possui maior tempo de duração."
          quem.fabrica: "Quartzolit SG"

    - Indivíduo:
        nome: ARGAM.BARI
        classe: Piso.Baritado
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Argamassa utilizada para proteção radiológica, usar em centros de saúde e clinicas de radioterapia, radiologia, medicina nuclear, etc."
          uso: "Sala de radioterapia"
          quem.fabrica: "Barimix"

    - Indivíduo:
        nome: TACO.7x21
        classe: Piso.Taco
        Fatos:
          é.colada.com: "ARGAM.AC.I"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Peça de taco para pisos de madeira."
          espessura: "1,1"
          largura: "7"
          comprimento: "21"
          uso: "Salas"
          quem.fabrica: "Madipé"

    - Indivíduo:
        nome: CE.25x25
        classe: Parede.Paginada
        Fatos:
          é.colada.com: "ARGAM.AC.I"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Peça para revestimento de pisos ou paredes. Deve ser colocado com paginação definida. Marca Eliane.CE.25x25"
          espessura: "1,1"
          largura: "25"
          comprimento: "25"
          uso: "Banheiro"
          quem.fabrica: "Eliane"
          quem.fabrica: "Portobello"

    - Indivíduo:
        nome: CE.30x60
        classe: Parede.Paginada
        Fatos:
          é.colada.com: "ARGAM.AC.II"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Peça para revestimento de pisos ou paredes. Deve ser colocado com paginação definida. Marca Eliane.CE.30x60"
          espessura: "1,1"
          largura: "30"
          comprimento: "60"
          uso: "Varanda"
          quem.fabrica: "Eliane"
          quem.fabrica: "Portobello"

    - Indivíduo:
        nome: CE.50x10
        classe: Parede.Paginada
        Fatos:
          é.colada.com: "ARGAM.AC.I"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Peça para revestimento de pisos ou paredes. Deve ser colocado com paginação definida. Marca Eliane.CE.50x10"
          espessura: "1,1"
          largura: "50"
          comprimento: "10"
          uso: "Banheiro"
          quem.fabrica: "Eliane"
          quem.fabrica: "Portobello"

    - Indivíduo:
        nome: CE.60x60
        classe: Parede.Paginada
        Fatos:
          é.colada.com: "ARGAM.AC.III"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Peça para revestimento de pisos ou paredes. Deve ser colocado com paginação definida. Marca Eliane.CE.60x60"
          espessura: "1,1"
          largura: "60"
          comprimento: "60"
          uso: "Banheiro"
          quem.fabrica: "Eliane"
          quem.fabrica: "Portobello"

    - Indivíduo:
        nome: CE.60x14
        classe: Parede.Paginada
        Fatos:
          é.colada.com: "ARGAM.AC.I"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Peça para revestimento de pisos ou paredes. Deve ser colocado com paginação definida. Marca Eliane.CE.60x14"
          espessura: "1,1"
          largura: "60"
          comprimento: "14,5"
          uso: "Banheiro"
          quem.fabrica: "Eliane"
          quem.fabrica: "Portobello"

    - Indivíduo:
        nome: CE.60x9
        classe: Parede.Paginada
        Fatos:
          é.colada.com: "ARGAM.AC.I"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Peça para revestimento de pisos ou paredes. Deve ser colocado com paginação definida. Marca Eliane.CE.60x9"
          espessura: "1,1"
          largura: "60"
          comprimento: "9,5"
          uso: "Banheiro"
          quem.fabrica: "Eliane"
          quem.fabrica: "Portobello"

    - Indivíduo:
        nome: CE.60x10
        classe: Parede.Paginada
        Fatos:
          é.colada.com: "ARGAM.AC.II"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Peça para revestimento de pisos ou paredes. Deve ser colocado com paginação definida. Marca Eliane.CE.60x10"
          espessura: "1,1"
          largura: "60"
          comprimento: "10"
          uso: "Varanda"
          quem.fabrica: "Eliane"
          quem.fabrica: "Portobello"

    - Indivíduo:
        nome: CE.70x70
        classe: Parede.Paginada
        Fatos:
          é.colada.com: "ARGAM.AC.III"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Peça para revestimento de pisos ou paredes. Deve ser colocado com paginação definida. Marca Eliane.CE.70x70"
          espessura: "1,1"
          largura: "70"
          comprimento: "70"
          uso: "Banheiro"
          quem.fabrica: "Eliane"
          quem.fabrica: "Portobello"

    - Indivíduo:
        nome: CE.80x80
        classe: Parede.Paginada
        Fatos:
          é.colada.com: "ARGAM.AC.III"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Peça para revestimento de pisos ou paredes. Deve ser colocado com paginação definida. Marca Eliane.CE.80x80"
          espessura: "1,1"
          largura: "80"
          comprimento: "80"
          uso: "Banheiro"
          quem.fabrica: "Eliane"
          quem.fabrica: "Portobello"

    - Indivíduo:
        nome: CE.80x29
        classe: Parede.Paginada
        Fatos:
          é.colada.com: "ARGAM.AC.I"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Peça para revestimento de pisos ou paredes. Deve ser colocado com paginação definida. Marca Eliane.CE.80x29"
          espessura: "1,1"
          largura: "80"
          comprimento: "29,8"
          uso: "Banheiro"
          quem.fabrica: "Eliane"
          quem.fabrica: "Portobello"

    - Indivíduo:
        nome: CE.80x14
        classe: Parede.Paginada
        Fatos:
          é.colada.com: "ARGAM.AC.I"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Peça para revestimento de pisos ou paredes. Deve ser colocado com paginação definida. Marca Eliane.CE.80x14"
          espessura: "1,1"
          largura: "80"
          comprimento: "14,5"
          uso: "Banheiro"
          quem.fabrica: "Eliane"
          quem.fabrica: "Portobello"

    - Indivíduo:
        nome: CE.80x9
        classe: Parede.Paginada
        Fatos:
          é.colada.com: "ARGAM.AC.I"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Peça para revestimento de pisos ou paredes. Deve ser colocado com paginação definida. Marca Eliane.CE.80x9"
          espessura: "1,1"
          largura: "80"
          comprimento: "9,5"
          uso: "Banheiro"
          quem.fabrica: "Eliane"
          quem.fabrica: "Portobello"

    - Indivíduo:
        nome: CE.90x90
        classe: Parede.Paginada
        Fatos:
          é.colada.com: "ARGAM.AC.III"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Peça para revestimento de pisos ou paredes. Deve ser colocado com paginação definida. Marca Eliane.CE.90x90"
          espessura: "1,1"
          largura: "90"
          comprimento: "90"
          uso: "Banheiro"
          quem.fabrica: "Eliane"
          quem.fabrica: "Portobello"

    - Indivíduo:
        nome: CE.90x14
        classe: Parede.Paginada
        Fatos:
          é.colada.com: "ARGAM.AC.I"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Peça para revestimento de pisos ou paredes. Deve ser colocado com paginação definida. Marca Eliane.CE.90x14"
          espessura: "1,1"
          largura: "90"
          comprimento: "14,5"
          uso: "Banheiro"
          quem.fabrica: "Eliane"
          quem.fabrica: "Portobello"

    - Indivíduo:
        nome: CE.120x60
        classe: Parede.Paginada
        Fatos:
          é.colada.com: "ARGAM.AC.III"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Peça para revestimento de pisos ou paredes. Deve ser colocado com paginação definida. Marca Eliane.CE.120x60"
          espessura: "1,1"
          largura: "120"
          comprimento: "60"
          uso: "Banheiro"
          quem.fabrica: "Eliane"
          quem.fabrica: "Portobello"

    - Indivíduo:
        nome: CE.120x29
        classe: Parede.Paginada
        Fatos:
          é.colada.com: "ARGAM.AC.III"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Peça para revestimento de pisos ou paredes. Deve ser colocado com paginação definida. Marca Eliane.CE.120x29"
          espessura: "1,1"
          largura: "120"
          comprimento: "29,4"
          uso: "Banheiro"
          quem.fabrica: "Eliane"
          quem.fabrica: "Portobello"

    - Indivíduo:
        nome: BCE.M.10x40
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco de concreto estrutural para paredes de 10 cm nominal."
          espessura: "9"
          largura: "19"
          comprimento: "39"
          uso: "Estrutural"
          quem.fabrica: "JCRB"

    - Indivíduo:
        nome: BCE.M.15x40
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco de concreto estrutural para paredes de 15 cm nominal."
          espessura: "14"
          largura: "19"
          comprimento: "39"
          uso: "Estrutural"
          quem.fabrica: "JCRB"

    - Indivíduo:
        nome: BCE.M.20x40
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco de concreto estrutural para paredes de 20 cm nominal."
          espessura: "19"
          largura: "19"
          comprimento: "39"
          uso: "Estrutural"
          quem.fabrica: "JCRB"

    - Indivíduo:
        nome: BBA.M.10x20
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado tipo baiano para paredes de 10 cm nominal."
          espessura: "9"
          largura: "19"
          comprimento: "19"
          peso.médio: "2,3"
          uso: "Vedação"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BBA.M.10x30
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado tipo baiano para paredes de 10 cm nominal."
          espessura: "9"
          largura: "19"
          comprimento: "29"
          peso.médio: "3,2"
          uso: "Vedação"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BBA.M.10x40
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado tipo baiano para paredes de 10 cm nominal."
          espessura: "9"
          largura: "19"
          comprimento: "39"
          peso.médio: "4,5"
          uso: "Vedação"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BBA.M.12x25
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado tipo baiano para paredes de 15 cm nominal."
          espessura: "11,5"
          largura: "14"
          comprimento: "24"
          peso.médio: "2,3"
          uso: "Vedação"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BBA.M.12x40
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado tipo baiano para paredes de 15 cm nominal."
          espessura: "11,5"
          largura: "19"
          comprimento: "39"
          peso.médio: "5,1"
          uso: "Vedação"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BBA.M.15x30
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado tipo baiano para paredes de 20 cm nominal."
          espessura: "14"
          largura: "19"
          comprimento: "29"
          peso.médio: "4,5"
          uso: "Vedação"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BBA.M.15x40
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado tipo baiano para paredes de 20 cm nominal."
          espessura: "14"
          largura: "19"
          comprimento: "39"
          peso.médio: "6,4"
          uso: "Vedação"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BBA.M.20x30
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado tipo baiano para paredes de 25 cm nominal."
          espessura: "19"
          largura: "19"
          comprimento: "29"
          peso.médio: "5,3"
          uso: "Vedação"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BFU.M.10x20
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado para paredes de 10 cm nominal."
          espessura: "9"
          largura: "19"
          comprimento: "19"
          peso.médio: "3,3"
          uso: "Vedação"
          quem.fabrica: "Braúnas"

    - Indivíduo:
        nome: BFU.M.10x30
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado para paredes de 10 cm nominal."
          espessura: "9"
          largura: "19"
          comprimento: "29"
          peso.médio: "4,5"
          uso: "Vedação"
          quem.fabrica: "Braúnas"

    - Indivíduo:
        nome: BFU.M.10x40
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado para paredes de 10 cm nominal."
          espessura: "9"
          largura: "19"
          comprimento: "39"
          peso.médio: "5,3"
          uso: "Vedação"
          quem.fabrica: "Braúnas"

    - Indivíduo:
        nome: BFU.M.12x30
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado para paredes de 15 cm nominal de argila cozida em forno a alta temperatura."
          espessura: "11,5"
          largura: "19"
          comprimento: "39"
          peso.médio: "5,2"
          uso: "Estrutural"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BFU.M.12x15
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado para paredes de 15 cm nominal de argila cozida em forno a alta temperatura."
          espessura: "11,5"
          largura: "19"
          comprimento: "14"
          peso.médio: "2,6"
          uso: "Estrutural"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BFU.M.12x40
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado para paredes de 15 cm nominal de argila cozida em forno a alta temperatura."
          espessura: "11,5"
          largura: "19"
          comprimento: "39"
          peso.médio: "6,5"
          uso: "Estrutural"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BFU.M.12x20
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado para paredes de 15 cm nominal de argila cozida em forno a alta temperatura."
          espessura: "11,5"
          largura: "19"
          comprimento: "19"
          peso.médio: "3,6"
          uso: "Estrutural"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BFU.M.15x30
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado para paredes de 20 cm nominal de argila cozida em forno a alta temperatura."
          espessura: "14"
          largura: "19"
          comprimento: "29"
          peso.médio: "5,7"
          uso: "Estrutural"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BFU.M.15x15
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado para paredes de 20 cm nominal de argila cozida em forno a alta temperatura."
          espessura: "14"
          largura: "19"
          comprimento: "14"
          peso.médio: "3,1"
          uso: "Estrutural"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BFU.M.15x40
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado para paredes de 20 cm nominal de argila cozida em forno a alta temperatura."
          espessura: "14"
          largura: "19"
          comprimento: "39"
          peso.médio: "6,7"
          uso: "Estrutural"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BFU.M.15x20
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado para paredes de 20 cm nominal de argila cozida em forno a alta temperatura."
          espessura: "14"
          largura: "19"
          comprimento: "19"
          peso.médio: "4,7"
          uso: "Estrutural"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BFU.M.20x30
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado para paredes de 25 cm nominal de argila cozida em forno a alta temperatura."
          espessura: "19"
          largura: "19"
          comprimento: "29"
          peso.médio: "7,3"
          uso: "Estrutural"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BFU.M.20x15
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado para paredes de 25 cm nominal de argila cozida em forno a alta temperatura."
          espessura: "19"
          largura: "19"
          comprimento: "14"
          peso.médio: "4,3"
          uso: "Estrutural"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BFU.M.20x40
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado para paredes de 25 cm nominal de argila cozida em forno a alta temperatura."
          espessura: "19"
          largura: "19"
          comprimento: "30"
          peso.médio: "8,7"
          uso: "Estrutural"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BFU.M.20x20
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco cerâmico furado para paredes de 25 cm nominal de argila cozida em forno a alta temperatura."
          espessura: "19"
          largura: "19"
          comprimento: "19"
          peso.médio: "5,7"
          uso: "Estrutural"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BGEA
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco de gesso alveolar."
          espessura: "7"
          largura: "66,7"
          comprimento: "50"
          peso.médio: "18"
          quem.fabrica: "JK América"

    - Indivíduo:
        nome: BCCA
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Bloco de concreto celular autoclavado."
          espessura: "10"
          largura: "30"
          comprimento: "60"
          quem.fabrica: "Sical"

    - Indivíduo:
        nome: Tijolo.A
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Tijolo maciço laminado para fachada."
          espessura: "5,5"
          largura: "11"
          comprimento: "23"
          peso.médio: "2,6"
          uso: "Fachada"
          quem.fabrica: "Braúnas"

    - Indivíduo:
        nome: Tijolo.C
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Tijolo cerâmico comúm."
          espessura: "6"
          largura: "10"
          comprimento: "22"
          peso.médio: "2,6"
          quem.fabrica: "Cerâmica RBR"

    - Indivíduo:
        nome: TJ100
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Tijolo de solo-cimento prensado tipo Tijolito."
          espessura: "11"
          largura: "10"
          comprimento: "22"
          quem.fabrica: "Em obra"

    - Indivíduo:
        nome: TJ101
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Meio-Tijolo de solo-cimento prensado tipo Tijolito."
          espessura: "11"
          largura: "10"
          comprimento: "11"
          quem.fabrica: "Em obra"

    - Indivíduo:
        nome: TJ102
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Tijolo de solo-cimento prensado tipo Tijolito com 1 abertura para instações."
          espessura: "11"
          largura: "10"
          comprimento: "22"
          quem.fabrica: "Em obra"

    - Indivíduo:
        nome: TJ103
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Tijolo de solo-cimento prensado tipo Tijolito com 1 abertura para instações."
          espessura: "11"
          largura: "10"
          comprimento: "22"
          quem.fabrica: "Em obra"

    - Indivíduo:
        nome: TJ104
        classe: Parede.Núcleo
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Tijolo de solo-cimento prensado tipo Tijolito com 2 aberturas para instações."
          espessura: "11"
          largura: "10"
          comprimento: "22"
          quem.fabrica: "Em obra"

    - Indivíduo:
        nome: CAU.M.10x30
        classe: Canaleta.U
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Canaleta cerâmica U para vergas e contravergas em aberturas de paredes de 10 cm."
          espessura: "9"
          largura: "19"
          comprimento: "29"
          peso.médio: "3,5"
          uso: "Estrutural"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: CAU.M.12x30
        classe: Canaleta.U
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Canaleta cerâmica U para vergas e contravergas em aberturas de paredes de 15 cm."
          espessura: "11,5"
          largura: "19"
          comprimento: "29"
          peso.médio: "3,8"
          uso: "Estrutural"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: CAU.M.15x30
        classe: Canaleta.U
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Canaleta cerâmica U para vergas e contravergas em aberturas de paredes de 20 cm."
          espessura: "14"
          largura: "19"
          comprimento: "29"
          peso.médio: "4,5"
          uso: "Estrutural"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: CAU.M.20x30
        classe: Canaleta.U
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Canaleta cerâmica U para vergas e contravergas em aberturas de paredes de 25 cm."
          espessura: "19"
          largura: "19"
          comprimento: "29"
          peso.médio: "5"
          uso: "Estrutural"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: CAJ.M.10x30
        classe: Canaleta.J
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Canaleta cerâmica J para cintas e finalização da laje em paredes de 10 cm."
          espessura: "9"
          largura: "19"
          comprimento: "29"
          peso.médio: "3,5"
          uso: "Estrutural"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: CAJ.M.12x30
        classe: Canaleta.J
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Canaleta cerâmica J para cintas e finalização da laje em paredes de 15 cm."
          espessura: "11,5"
          largura: "19"
          comprimento: "29"
          peso.médio: "3,8"
          uso: "Estrutural"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: CAJ.M.15x30
        classe: Canaleta.J
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Canaleta cerâmica J para cintas e finalização da laje em paredes de 20 cm."
          espessura: "14"
          largura: "19"
          comprimento: "29"
          peso.médio: "4,5"
          uso: "Estrutural"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: CAJ.M.20x30
        classe: Canaleta.J
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Canaleta cerâmica J para cintas e finalização da laje em paredes de 25 cm."
          espessura: "19"
          largura: "19"
          comprimento: "29"
          peso.médio: "5"
          uso: "Estrutural"
          quem.fabrica: "Empo"

    - Indivíduo:
        nome: BAF.35x62x125
        classe: Baffle.Linear
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Baffle acústico suspenso tipo linear para absorção sonora."
          espessura: "3,5"
          altura: "62,5"
          comprimento: "125"
          uso: "Restaurante"
          quem.fabrica: "Sonex"
          absorção.sonora.125: "0,15"
          absorção.sonora.250: "0,48"
          absorção.sonora.500: "0,76"
          absorção.sonora.1k: "0,86"
          absorção.sonora.2k: "1,08"
          absorção.sonora.4k: "1,03"
          nrc: "0,8"

    - Indivíduo:
        nome: BAF.35x31x125
        classe: Baffle.Linear
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Baffle acústico suspenso tipo linear para absorção sonora."
          espessura: "3,5"
          altura: "31,2"
          comprimento: "125"
          uso: "Restaurante"
          quem.fabrica: "Sonex"
          absorção.sonora.125: "0,15"
          absorção.sonora.250: "0,48"
          absorção.sonora.500: "0,76"
          absorção.sonora.1k: "0,86"
          absorção.sonora.2k: "1,08"
          absorção.sonora.4k: "1,03"
          nrc: "0,8"

    - Indivíduo:
        nome: BAF.35x15x125
        classe: Baffle.Linear
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Baffle acústico suspenso tipo linear para absorção sonora."
          espessura: "3,5"
          altura: "15,6"
          comprimento: "125"
          uso: "Restaurante"
          quem.fabrica: "Sonex"
          absorção.sonora.125: "0,15"
          absorção.sonora.250: "0,48"
          absorção.sonora.500: "0,76"
          absorção.sonora.1k: "0,86"
          absorção.sonora.2k: "1,08"
          absorção.sonora.4k: "1,03"
          nrc: "0,8"

    - Indivíduo:
        nome: BAF.80x120
        classe: Baffle.Linear
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Baffle acústico retangular da Divisystem suspenso tipo linear para absorção sonora."
          espessura: "4"
          altura: "20"
          comprimento: "80"
          uso: "Restaurante"
          quem.fabrica: "DiviSystem"
          absorção.sonora.125: "0,71"
          absorção.sonora.250: "1,11"
          absorção.sonora.500: "1,45"
          absorção.sonora.1k: "2,03"
          absorção.sonora.2k: "2,08"
          absorção.sonora.4k: "1,96"

    - Indivíduo:
        nome: BAF.80x20
        classe: Baffle.Linear
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Baffle acústico retangular da Divisystem suspenso tipo linear para absorção sonora."
          espessura: "4"
          altura: "20"
          comprimento: "120"
          uso: "Restaurante"
          quem.fabrica: "DiviSystem"
          absorção.sonora.125: "0,71"
          absorção.sonora.250: "1,11"
          absorção.sonora.500: "1,45"
          absorção.sonora.1k: "2,03"
          absorção.sonora.2k: "2,08"
          absorção.sonora.4k: "1,96"

    - Indivíduo:
        nome: BAF.120x20
        classe: Baffle.Linear
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Baffle acústico retangular da Divisystem suspenso tipo linear para absorção sonora."
          espessura: "4"
          altura: "20"
          comprimento: "120"
          uso: "Restaurante"
          quem.fabrica: "DiviSystem"
          absorção.sonora.125: "0,71"
          absorção.sonora.250: "1,11"
          absorção.sonora.500: "1,45"
          absorção.sonora.1k: "2,03"
          absorção.sonora.2k: "2,08"
          absorção.sonora.4k: "1,96"

    - Indivíduo:
        nome: BAF.120x40
        classe: Baffle.Linear
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Baffle acústico retangular da Divisystem suspenso tipo linear para absorção sonora."
          espessura: "4"
          altura: "40"
          comprimento: "120"
          uso: "Restaurante"
          quem.fabrica: "DiviSystem"
          absorção.sonora.125: "0,71"
          absorção.sonora.250: "1,11"
          absorção.sonora.500: "1,45"
          absorção.sonora.1k: "2,03"
          absorção.sonora.2k: "2,08"
          absorção.sonora.4k: "1,96"

    - Indivíduo:
        nome: BAF.180x40
        classe: Baffle.Linear
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Baffle acústico retangular da Divisystem suspenso tipo linear para absorção sonora."
          espessura: "4"
          altura: "40"
          comprimento: "180"
          uso: "Restaurante"
          quem.fabrica: "DiviSystem"
          absorção.sonora.125: "0,71"
          absorção.sonora.250: "1,11"
          absorção.sonora.500: "1,45"
          absorção.sonora.1k: "2,03"
          absorção.sonora.2k: "2,08"
          absorção.sonora.4k: "1,96"

    - Indivíduo:
        nome: PLA.125x62
        classe: Placa.Mineral
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Placa de forro modular retangular 1250 x 625 x 25mm de fibra mineral com textura fina desempenho total acoustics Armstrong."
          espessura: "2,5"
          largura: "62,5"
          comprimento: "125"
          uso: "Escritório"
          quem.fabrica: "Armstrong"
          nrc: "0,85"

    - Indivíduo:
        nome: NAQ.120
        classe: Nuvem.Quadrada
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Nuvem acústica quadrada da Divisystem suspenso tipo linear para absorção sonora cor branca."
          espessura: "4"
          largura: "120"
          comprimento: "120"
          uso: "Restaurante"
          quem.fabrica: "DiviSystem"
          absorção.sonora.125: "0,71"
          absorção.sonora.250: "1,11"
          absorção.sonora.500: "1,45"
          absorção.sonora.1k: "2,03"
          absorção.sonora.2k: "2,08"
          absorção.sonora.4k: "1,96"

    - Indivíduo:
        nome: NAC.120
        classe: Nuvem.Circular
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Nuvem acústica circular da Divisystem suspenso tipo linear para absorção sonora cor branca."
          espessura: "4"
          diâmetro: "120"
          uso: "Restaurante"
          quem.fabrica: "DiviSystem"
          absorção.sonora.125: "0,71"
          absorção.sonora.250: "1,11"
          absorção.sonora.500: "1,45"
          absorção.sonora.1k: "2,03"
          absorção.sonora.2k: "2,08"
          absorção.sonora.4k: "1,96"

    - Indivíduo:
        nome: FOR.01
        classe: Placas.Moduladas
        Fatos:
          é.montado.com: "PLA.125x62"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Forro do escritório de placas modulares."
          uso: "Escritório"
          quem.fabrica: "DiviSystem"
          nrc: "0,85"

    - Indivíduo:
        nome: DWA.01
        classe: Placa.Cimentícia
        Fatos:
          é.chapa.de: "Divisória.01"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Chapa cimentícia Kauf Aquapanel."
          espessura: "8"
          largura: "1,2"
          comprimento: "2,4"
          peso.médio: "31,68"
          quem.fabrica: "Kauf"

    - Indivíduo:
        nome: DWA.02
        classe: Placa.Gesso.Acartonado
        Fatos:
          é.chapa.de: "Divisória.02"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Chapa cimentícia Kauf Drywall Diamant."
          espessura: "12,5"
          largura: "1,2"
          comprimento: "2,4"
          peso.médio: "34,56"
          quem.fabrica: "Kauf"

    - Indivíduo:
        nome: EUC.01
        classe: Placa.Eucatex
        Fatos:
          é.chapa.de: "Divisória.03"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Chapa tipo Eucatex para uma divisória eucatex."
          espessura: "35"
          largura: "1,2"
          comprimento: "2,11"
          peso.médio: "22"
          quem.fabrica: "Eucatex"

    - Indivíduo:
        nome: VID.12
        classe: Vidro.Laminado
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Vidro laminado de 12 mm para divisória."
          espessura: "1,2"
          quem.fabrica: "Neocom"

    - Indivíduo:
        nome: VID.08
        classe: Vidro.Plumbífero
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Vidro plumbífero de 8 mm para proteção contra os raios X nocivos à saúde. Tem alta capacidade de blindar radiações ionizantes."
          espessura: "0,8"
          largura: "1,2"
          comprimento: "1,2"
          uso: "Sala de Tomografia"
          quem.fabrica: "BragaX"
          equivalência.pb: "2"

    - Indivíduo:
        nome: SAN.01
        classe: Placa.Laminada.TS
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Placa de laminado estrutural TS Alcoplac para divisória de box sanitário."
          quem.fabrica: "Neocom"

    - Indivíduo:
        nome: PLACA.32
        classe: Placa.Mineral
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Painel MDF perfurado Nexacustic 32, com face frisada. Com Plenum de 50 mm + lã de 50 mm."
          espessura: "1,6"
          largura: "16"
          comprimento: "243"
          peso.médio: "11"
          uso: "Sala de Audio"
          quem.fabrica: "Sonex"
          absorção.sonora.125: "0,41"
          absorção.sonora.250: "1,02"
          absorção.sonora.500: "0,9"
          absorção.sonora.1k: "0,7"
          absorção.sonora.2k: "0,47"
          absorção.sonora.4k: "0,44"
          nrc: "0,8"

    - Indivíduo:
        nome: PLACA.40
        classe: Placa.Mineral
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Painel MDF perfurado Nexacustic 40, com face frisada. Com Plenum de 50 mm + lã de 50 mm."
          espessura: "1,6"
          largura: "16"
          comprimento: "274"
          peso.médio: "11"
          uso: "Sala de Audio"
          quem.fabrica: "Sonex"
          absorção.sonora.125: "0,45"
          absorção.sonora.250: "0,96"
          absorção.sonora.500: "0,92"
          absorção.sonora.1k: "0,62"
          absorção.sonora.2k: "0,41"
          absorção.sonora.4k: "0,41"
          nrc: "0,75"

    - Indivíduo:
        nome: Divisória.01
        classe: Drywall
        Fatos:
          é.emplacada.com: "DWA.02"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Divisória Drywall."
          quem.fabrica: "Em obra"
          categoria.revit: "[ OST_Walls  ]"
          classe.ifc: "[ IfcWall  ]"

    - Indivíduo:
        nome: Divisória.02
        classe: Drywall.Acústico
        Fatos:
          é.emplacada.com: "DWA.02"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Divisória Drywall com tratamento acústico."
          quem.fabrica: "Em obra"
          categoria.revit: "[ OST_Walls  ]"
          classe.ifc: "[ IfcWall  ]"

    - Indivíduo:
        nome: Divisória.03
        classe: Divisória.Naval
        Fatos:
          é.emplacada.com: "EUC.01"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Divisória naval."
          quem.fabrica: "Em obra"
          categoria.revit: "[ OST_Walls  ]"
          classe.ifc: "[ IfcWall  ]"

    - Indivíduo:
        nome: Divisória.04
        classe: Divisória.Vidro
        Fatos:
          é.chapa.de: "VID.12"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Divisória de vidro."
          quem.fabrica: "Em obra"
          categoria.revit: "[ OST_Walls  ]"
          classe.ifc: "[ IfcWall  ]"

    - Indivíduo:
        nome: Divisória.05
        classe: Divisória.Pedra
        Fatos:
          é.chapa.de: "SAN.01"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Divisória sanitária de placas de granilite."
          quem.fabrica: "Em obra"
          categoria.revit: "[ OST_Walls  ]"
          classe.ifc: "[ IfcWall  ]"

    - Indivíduo:
        nome: Parede.01
        classe: Parede.Interna.Alta
        Fatos:
          é.assentada.com: "Tijolo.C"
          é.fiada.meia.vez: "Tijolo.C"
          é.revestida.com: "CE.80x80"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Parede de tijolo comúm com tijolos assentados meia vez (assentamento cutelo ou fação)."
          resistência.ao.fogo: "60"
          quem.fabrica: "Em obra"
          categoria.revit: "[ OST_Walls  ]"
          classe.ifc: "[ IfcWall  ]"

    - Indivíduo:
        nome: Parede.02
        classe: Parede.Interna.Alta
        Fatos:
          é.assentada.com: "Tijolo.C"
          é.fiada.uma.vez: "Tijolo.C"
          é.revestida.com: "CE.80x80"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Parede de tijolo comúm com tijolos assentados uma vez (assentamento tição)."
          resistência.ao.fogo: "120"
          quem.fabrica: "Em obra"
          categoria.revit: "[ OST_Walls  ]"
          classe.ifc: "[ IfcWall  ]"

    - Indivíduo:
        nome: Parede.03
        classe: Parede.Interna.Alta
        Fatos:
          é.assentada.com: "Tijolo.A"
          é.fiada.uma.vez: "Tijolo.A"
          é.revestida.com: "CE.80x80"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Parede de tijolo comúm com tijolos assentados uma vez (assentamento tição)."
          resistência.ao.fogo: "120"
          quem.fabrica: "Em obra"
          categoria.revit: "[ OST_Walls  ]"
          classe.ifc: "[ IfcWall  ]"

    - Indivíduo:
        nome: Parede.04
        classe: Parede.Interna.Alta
        Fatos:
          é.assentada.com: "BFU.M.10x40"
          é.fiada.meia.vez: "BFU.M.10x40"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Parede de blocos de concreto para vedação assentados meia vez."
          quem.fabrica: "Em obra"
          categoria.revit: "[ OST_Walls  ]"
          classe.ifc: "[ IfcWall  ]"

    - Indivíduo:
        nome: Parede.05
        classe: Parede.Interna.Alta
        Fatos:
          é.assentada.com: "BFU.M.10x40"
          é.fiada.meia.vez: "BFU.M.10x40"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Parede de blocos de concreto para vedação assentados meia vez."
          quem.fabrica: "Em obra"
          categoria.revit: "[ OST_Walls  ]"
          classe.ifc: "[ IfcWall  ]"

    - Indivíduo:
        nome: Parede.06
        classe: Parede.Interna.Alta
        Fatos:
          é.assentada.com: "BFU.M.10x40"
          é.fiada.meia.vez: "BFU.M.10x40"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Parede de blocos de concreto para vedação assentados meia vez."
          quem.fabrica: "Em obra"
          categoria.revit: "[ OST_Walls  ]"
          classe.ifc: "[ IfcWall  ]"

    - Indivíduo:
        nome: Parede.07
        classe: Parede.Interna.Alta
        Fatos:
          é.assentada.com: "BFU.M.10x40"
          é.fiada.meia.vez: "BFU.M.10x40"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Parede de blocos de concreto para vedação assentados meia vez."
          quem.fabrica: "Em obra"
          categoria.revit: "[ OST_Walls  ]"
          classe.ifc: "[ IfcWall  ]"

    - Indivíduo:
        nome: Parede.08
        classe: Parede.Interna.Alta
        Fatos:
          é.assentada.com: "BFU.M.10x40"
          é.fiada.meia.vez: "BFU.M.10x40"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Parede de bloco cerâmico furado"
          quem.fabrica: "Em obra"
          categoria.revit: "[ OST_Walls  ]"
          classe.ifc: "[ IfcWall  ]"

    - Indivíduo:
        nome: Parede.09
        classe: Parede.Interna.Alta
        Fatos:
          é.assentada.com: "BFU.M.10x40"
          é.fiada.meia.vez: "BFU.M.10x40"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Parede de bloco cerâmico furado"
          quem.fabrica: "Em obra"
          categoria.revit: "[ OST_Walls  ]"
          classe.ifc: "[ IfcWall  ]"

    - Indivíduo:
        nome: Parede.10
        classe: Parede.Interna.Alta
        Fatos:
          é.assentada.com: "BFU.M.10x40"
          é.fiada.meia.vez: "BFU.M.10x40"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Parede de bloco cerâmico furado"
          quem.fabrica: "Em obra"
          categoria.revit: "[ OST_Walls  ]"
          classe.ifc: "[ IfcWall  ]"

    - Indivíduo:
        nome: Parede.11
        classe: Parede.Interna.Alta
        Fatos:
          é.assentada.com: "BFU.M.10x40"
          é.fiada.meia.vez: "BFU.M.10x40"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Parede de bloco cerâmico furado"
          quem.fabrica: "Em obra"
          categoria.revit: "[ OST_Walls  ]"
          classe.ifc: "[ IfcWall  ]"

    - Indivíduo:
        nome: Parede.12
        classe: Parede.Interna.Alta
        Fatos:
          é.assentada.com: "BGEA"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Parede de bloco de gesso alveolar"
          quem.fabrica: "Em obra"
          categoria.revit: "[ OST_Walls  ]"
          classe.ifc: "[ IfcWall  ]"

    - Indivíduo:
        nome: Parede.13
        classe: Parede.Interna.Alta
        Fatos:
          é.assentada.com: "BCCA"
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Parede de bloco de concreto celular autoclavado."
          quem.fabrica: "Em obra"
          categoria.revit: "[ OST_Walls  ]"
          classe.ifc: "[ IfcWall  ]"

    - Indivíduo:
        nome: Telha_PO
        classe: Telhado
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Telhado de fibrocimento de Pequenas ondas"
          altura.nominal.da.onda: "15 ≤    h ≤ 25"
          espessura.nominal: "4"
          classe: "PO"
          quem.fabrica: "Eternit"
          carga.mínima.ruptura.saturada: "550"
          norma: "Aplica a NBR 15210-1:2025"
          categoria.revit: "[ OST_Roofs  ]"
          classe.ifc: "[ IfcRoof  ]"

    - Indivíduo:
        nome: Telha_MO4
        classe: Telhado
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Telhado de fibrocimento de Médias ondas"
          altura.nominal.da.onda: "25 <    h ≤ 40"
          espessura.nominal: "4"
          classe: "MO4"
          quem.fabrica: "Eternit"
          carga.mínima.ruptura.saturada: "700"
          norma: "Aplica a NBR 15210-1:2025"
          categoria.revit: "[ OST_Roofs  ]"
          classe.ifc: "[ IfcRoof  ]"

    - Indivíduo:
        nome: Telha_MO5
        classe: Telhado
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Telhado de fibrocimento de Médias ondas"
          altura.nominal.da.onda: "25 <    h ≤ 40"
          espessura.nominal: "5"
          classe: "MO5"
          quem.fabrica: "Eternit"
          carga.mínima.ruptura.saturada: "900"
          norma: "Aplica a NBR 15210-1:2025"
          categoria.revit: "[ OST_Roofs  ]"
          classe.ifc: "[ IfcRoof  ]"

    - Indivíduo:
        nome: Telha_GO5
        classe: Telhado
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Telhado de fibrocimento de Grandes ondas"
          altura.nominal.da.onda: "40 <    h ≤ 105"
          espessura.nominal: "5"
          classe: "GO5"
          quem.fabrica: "Eternit"
          carga.mínima.ruptura.saturada: "2250"
          norma: "Aplica a NBR 15210-1:2025"
          categoria.revit: "[ OST_Roofs  ]"
          classe.ifc: "[ IfcRoof  ]"

    - Indivíduo:
        nome: Telha_GO6
        classe: Telhado
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Telhado de fibrocimento de Grandes ondas"
          altura.nominal.da.onda: "40 <    h ≤ 105"
          espessura.nominal: "6"
          classe: "GO6"
          quem.fabrica: "Eternit"
          carga.mínima.ruptura.saturada: "2700"
          norma: "Aplica a NBR 15210-1:2025"
          categoria.revit: "[ OST_Roofs  ]"
          classe.ifc: "[ IfcRoof  ]"

    - Indivíduo:
        nome: Telha_GO7
        classe: Telhado
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Telhado de fibrocimento de Grandes ondas"
          altura.nominal.da.onda: "40 <    h ≤ 105"
          espessura.nominal: "7"
          classe: "GO7"
          quem.fabrica: "Eternit"
          carga.mínima.ruptura.saturada: "3150"
          norma: "Aplica a NBR 15210-1:2025"
          categoria.revit: "[ OST_Roofs  ]"
          classe.ifc: "[ IfcRoof  ]"

    - Indivíduo:
        nome: Telha_GO8
        classe: Telhado
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Telhado de fibrocimento de Grandes ondas"
          altura.nominal.da.onda: "40 <    h ≤ 105"
          espessura.nominal: "8"
          classe: "GO8"
          quem.fabrica: "Eternit"
          carga.mínima.ruptura.saturada: "3600"
          norma: "Aplica a NBR 15210-1:2025"
          categoria.revit: "[ OST_Roofs  ]"
          classe.ifc: "[ IfcRoof  ]"

    - Indivíduo:
        nome: Telha_GG6
        classe: Telhado
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Telhado de fibrocimento de Ondas Muito Grandes"
          altura.nominal.da.onda: "105 < h ≤ 150"
          espessura.nominal: "6"
          classe: "GG6"
          quem.fabrica: "Eternit"
          carga.mínima.ruptura.saturada: "5000"
          norma: "Aplica a NBR 15210-1:2025"
          categoria.revit: "[ OST_Roofs  ]"
          classe.ifc: "[ IfcRoof  ]"

    - Indivíduo:
        nome: Telha_GG7
        classe: Telhado
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Telhado de fibrocimento de Ondas Muito Grandes"
          altura.nominal.da.onda: "105 < h ≤ 150"
          espessura.nominal: "7"
          classe: "GG7"
          quem.fabrica: "Eternit"
          carga.mínima.ruptura.saturada: "6000"
          norma: "Aplica a NBR 15210-1:2025"
          categoria.revit: "[ OST_Roofs  ]"
          classe.ifc: "[ IfcRoof  ]"

    - Indivíduo:
        nome: Telha_GG8
        classe: Telhado
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Telhado de fibrocimento de Ondas Muito Grandes"
          altura.nominal.da.onda: "105 < h ≤ 150"
          espessura.nominal: "8"
          classe: "GG8"
          quem.fabrica: "Eternit"
          carga.mínima.ruptura.saturada: "7000"
          norma: "Aplica a NBR 15210-1:2025"
          categoria.revit: "[ OST_Roofs  ]"
          classe.ifc: "[ IfcRoof  ]"

    - Indivíduo:
        nome: Telha_TE7
        classe: Telhado
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Telhado de fibrocimento de Telha Estrutural L < 0.7"
          altura.nominal.da.onda: "150 < h"
          espessura.nominal: "8"
          classe: "TE7"
          quem.fabrica: "Eternit"
          carga.mínima.ruptura.saturada: "NE"
          carga.mínima.ruptura.seca: "1800"
          norma: "Aplica a NBR 15210-1:2025"
          categoria.revit: "[ OST_Roofs  ]"
          classe.ifc: "[ IfcRoof  ]"

    - Indivíduo:
        nome: Telha_TE8
        classe: Telhado
        Fatos:
          descrição: "Definição de um Indivíduo de Classe Conceitual. Não tem existência no projeto se não estiver representado por um Indivíduo da classe Projeto."
          descrição: "Telhado de fibrocimento de Telha Estrutural L >=0.7"
          altura.nominal.da.onda: "150 < h"
          espessura.nominal: "8"
          classe: "TE8"
          quem.fabrica: "Eternit"
          carga.mínima.ruptura.saturada: "NE"
          carga.mínima.ruptura.seca: "3700"
          norma: "Aplica a NBR 15210-1:2025"
          categoria.revit: "[ OST_Roofs  ]"
          classe.ifc: "[ IfcRoof  ]"

    - Indivíduo:
        nome: Projeto_A
        classe: Projeto
        Fatos:
          descrição: "Indivíduo Concreto do Projeto de Arquitetura."
          descrição: "Projeto de teste para formalização ontológica"
          tipo: "Faculdade"
          projeto.etapa: "Estudo preliminar"
          projeto.nome: "Projeto A"
          projeto.código: "PRJ001"
          categoria.revit: "[ OST_ProjectInformation : OST_ProjectBasePoint : OST_SitePoint : OST_SharedBasePoint ]"
          classe.ifc: "[ IfcProject : IfcText : IfcLabel ]"
          código.abnt: "[ 4U.70.10.02 ]"
          quem.criou: "Autor do projeto"

    - Indivíduo:
        nome: Prédio
        classe: Edificação
        Fatos:
          é.projeto.de: "Projeto_A"
          descrição: "Indivíduo Concreto de um projeto de edificação. É um tipo de classe Projeto.de.Edificação representado por um indivíduo através de propriedade de objeto (ex. é.projeto.de Projeto_01)"
          descrição: "Predio projetado denominado Predio A"
          categoria.revit: "[ OST_Mass  ]"
          classe.ifc: "[ IfcBuildingElementProxy ]"

    - Indivíduo:
        nome: Pisos
        classe: Piso
        Fatos:
          é.usado.em: "Projeto_A"
          descrição: "Indivíduo Concreto do Projeto de Pisos para o Projeto A."
          descrição: "Elementos concretos de pisos."
          categoria.revit: "[ OST_Floors  ]"
          classe.ifc: "[ IfcFloor ]"

    - Indivíduo:
        nome: Forros
        classe: Forro
        Fatos:
          é.usado.em: "Projeto_A"
          descrição: "Indivíduo Concreto do Projeto de Forros para o Projeto A."
          descrição: "Elementos concretos de forros."
          categoria.revit: "[ OST_Ceilings ]"
          classe.ifc: "[ IfcCovering ]"

    - Indivíduo:
        nome: Paredes
        classe: Parede
        Fatos:
          é.usado.em: "Projeto_A"
          é.tipo: "Parede.01"
          descrição: "Indivíduo Concreto do Projeto de Layout de Paredes para o Projeto A."
          descrição: "Elementos concretos de paredes e divisórias."
          categoria.revit: "[ OST_Walls ]"
          classe.ifc: "[ IfcWall ]"

    - Indivíduo:
        nome: Telhados
        classe: Cobertura
        Fatos:
          é.projeto.de: "Projeto_A"
          é.tipo: "Telha_PO"
          descrição: "Indivíduo Concreto de um projeto de arquitetura. É um tipo de classe Projeto que representa um indivíduo Conceitual através de uma propriedade de objeto (ex. é.projeto.de Projeto_01)"
          descrição: "Telhado projetado para o Predio A projetado"
          categoria.revit: "[ OST_Roofs  ]"
          classe.ifc: "[ IfcRoof  ]"

    - Indivíduo:
        nome: Piso_Sanit_01
        classe: Piso
        Fatos:
          é.projeto.de: "Pisos"
          é.tipo: "CE.25x25"
          é.revestido.com: "CE.25x25"
          descrição: "Indivíduo Concreto de um projeto de arquitetura. É um tipo de classe Projeto que representa um indivíduo Conceitual através de uma propriedade de objeto (ex. é.projeto.de Projeto_01)"
          descrição: "Acabamentos de pisos projetados para os Sanitarios"
          quem.fabricou: "Eternit"

    - Indivíduo:
        nome: Piso_Salas_01
        classe: Piso
        Fatos:
          é.projeto.de: "Pisos"
          é.tipo: "TACO.7x21"
          é.revestido.com: "TACO.7x21"
          descrição: "Indivíduo Concreto de um projeto de arquitetura. É um tipo de classe Projeto que representa um indivíduo Conceitual através de uma propriedade de objeto (ex. é.projeto.de Projeto_01)"
          descrição: "Acabamentos de pisos projetados para as Salas"

---
