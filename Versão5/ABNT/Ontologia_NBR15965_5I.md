---
type: NBR15965_5I
título: Arquivo de consulta do tema NBR15965_5I
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 30/12/2026 15:21:11
---
```yaml

Ontologia:
  Informação:
          DataHora: "30/12/2026 14:59:20"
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

    - Classe: NBR.I.Guia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Guias e Manuais"
        es: "Guías y manuales"
        en: "Guides & Manuals"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.10.10 ]"

    - Classe: NBR.I.Normativa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Normativas"
        es: "Reglamentos"
        en: "Regulations"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.10.30 ]"

    - Classe: NBR.I.Conselho
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Conselhos"
        es: "Consejos"
        en: "Advice"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.10.32.16.10 ]"

    - Classe: NBR.I.Órgão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Órgãos"
        es: "Órganos"
        en: "Organs"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.10.32.16.12 ]"

    - Classe: NBR.I.Publicação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Publicações"
        es: "Publicaciones"
        en: "Publications"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.10.34 ]"

    - Classe: NBR.I.Legislação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Legislação"
        es: "Legislación"
        en: "Legislation"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.10.48 ]"

    - Classe: NBR.I.Informação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Informação"
        es: "Información"
        en: "Information"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.10.52 ]"

    - Classe: NBR.I.Promocional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Promocional"
        es: "Promoción"
        en: "Promotional"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.10.56 ]"

    - Classe: NBR.I.Modelo.BIM
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Modelo BIM"
        es: "Modelo BIM"
        en: "BIM model"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.60.60.10.12 ]"

    - Classe: NBR.I.Financeira
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Financeira"
        es: "Finanzas"
        en: "Financial"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.60.86 ]"

    - Classe: NBR.I.Transferência.Imobiliária
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Transferências Imobiliárias"
        es: "Transferencias inmobiliarias"
        en: "Real Estate Transfers"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.80.14 ]"

    - Classe: NBR.I.Comunicação.Projetual
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Comunicação Projetual"
        es: "Comunicación del Proyecto"
        en: "Project Communication"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.80.30 ]"

    - Classe: NBR.I.Situação.Ambiental
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Relatórios e documentos da situação ambiental"
        es: "Informes y documentos de situación ambiental"
        en: "Environmental situation reports and documents"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.80.80.14 ]"

    - Classe: NBR.I.Localidade
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Informação da localidade do projeto"
        es: "Información sobre la ubicación del proyecto"
        en: "Project location information"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.80.80.16 ]"

    - Classe: NBR.I.Instalação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Informação de instalação"
        es: "Información de instalación"
        en: "Installation Information"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.80.80.18 ]"

    - Classe: NBR.I.Projeto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Informação de projeto"
        es: "Información del proyecto"
        en: "Project Information"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.80.86 ]"

    - Classe: NBR.I.Documental
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Informação da documentação do projeto"
        es: "Información sobre la documentación del proyecto"
        en: "Project documentation information"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.80.90 ]"

    - Classe: NBR.I.Contratual
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Informação de contratos"
        es: "Información del contrato"
        en: "Contract information"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.80.90.14 ]"

    - Classe: NBR.I.Aquisição
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Informação de compras e aquisição"
        es: "Compra e información de compra"
        en: "Purchasing and purchasing information"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.80.90.16 ]"

    - Classe: NBR.I.Conclusão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Informação de conclusão do projeto"
        es: "Información sobre la finalización del proyecto"
        en: "Project completion information"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.80.90.20 ]"

    - Classe: NBR.I.Mudança
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Informação de mudanças"
        es: "Información en movimiento"
        en: "Moving Information"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.80.90.22 ]"

    - Classe: NBR.I.Operacional
      Hierarquia:
        Niv1: Conceitos
        Niv2: Normativos
        Niv3: NBR.Temáticas
        Niv4: NBR.Informação
      Definição:
        pt: "Informação de operação"
        es: "Información de la operación"
        en: "Operation Information"
      Elementos:
        categoria.revit: "[ OST_Sheets : OST_TitleBlocks : OST_Revisions : OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"
      Códigos:
        código.abnt: "[ 5I.80.90.26 ]"

  Individuos:
    - Indivíduo:
        nome: BR_NACIONAL
        classe: De.Especificação.BR
        Fatos:
          descrição: "Conteiner principal da Especificação mínima de requisitos BIM para projetos da administração publica (Em desenvolvimento)."

    - Indivíduo:
        nome: NBR15965
        classe: Normativos
        Fatos:
          norma: "NBR 15.965"
          tema: "Normas"
          subtema: "Classificação de Projeto e Construção"
          descrição: "Norma Brasileira para a classificação de objetos da construção"

    - Indivíduo:
        nome: 5I.Parte7
        classe: NBR.Parte
        Fatos:
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Normas"
          subtema: "Parte 7 da NBR 15.965"
          descrição: "Parte 7 - Publicada em 2015"

    - Indivíduo:
        nome: 5I
        classe: NBR.5I
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Normas"
          subtema: "Informação documental da Construção"
          descrição: "Tema 5I - Informação documental da construção - Derivada da Tabela 36 de Omniclass"

    - Indivíduo:
        nome: 5I.10.10
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Índices"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.12
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Enciclopédias"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.12.10
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Wikipedia"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.14
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Ontologias"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.14.10
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Taxonomias"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.16
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Referências de terminologia"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.16.10
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Dicionários"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.16.12
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Glossários"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.16.14
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Léxico"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.16.16
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Tesauro"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.18
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Catálogos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.18.10
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Catálogos de produtos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.20
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Literatura sobre produtos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.22
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Listas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.22.10
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Listas de associados"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.22.12
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Listas de profissionais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.22.14
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Listas de fabricantes"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.22.16
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Listas telefônicas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.24
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Manuais de Instruções"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.24.10
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Manuais de equipamento"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.24.12
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Manuais de software"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.26
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Manuais Técnicos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.26.10
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Manuais técnicos de engenharia"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.28
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Guias"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.28.10
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Guias de prática comercial"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.28.10.10
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Guias promocionais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.28.10.12
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Guias de contabilidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.28.10.14
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Guias de relações humanas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.28.10.16
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Guias de seguros"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.28.12
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Guias de prática profissional"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.28.12.10
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Guias de práticas sustentáveis"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.28.12.12
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Guias de tecnologia de informação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.28.12.14
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Guias sobre gestão de processos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.28.12.14.10
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Guias de gestão de mudança"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.28.14
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Guias de gestão de informação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.28.16
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Guias para programação de recursos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.28.18
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Guias educacionais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.28.18.10
        classe: NBR.I.Guia
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Índices, Guias, Catálogos e Manuais"
          descrição: "Guias para registro"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.30
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Normas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.30.10
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Normas de classificação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.30.10.10
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Normas sobre metadados"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.30.12
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Normas técnicas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.30.14
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Engenharia de instalações hidráulicas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.30.14.10
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Normas BIM"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.30.14.12
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Normas para CAD"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.30.16
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Normas de desempenho"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.30.16.10
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Normas para sustentabilidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.30.16.10.10
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Normas de eficiência energética"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.30.16.12
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Normas ambientais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.30.16.12.10
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Normas de qualidade do ar interno (QAI/IAQ)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.30.16.14
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Normas para métodos de ensaio"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.30.18
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Normas para produtos ou materiais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.30.20
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Normas de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.30.22
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Normas para gestão de qualidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.32
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Documentos-modelo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.32.10
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Especificações principais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.32.12
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Documentos-padrão para aquisições e contratações"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.32.14
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Formulários-padrão"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.32.16
        classe: NBR.I.Normativa
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Normativas"
          descrição: "Formulários-padrão de contratos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.32.16.10
        classe: NBR.I.Conselho
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Conselhos e órgãos"
          descrição: "American Institute of Architects (AIA)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.32.16.12
        classe: NBR.I.Órgão
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Conselhos e órgãos"
          descrição: "Conselho de Arquitetura e Urbanismo (CAU)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.32.16.16
        classe: NBR.I.Órgão
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Conselhos e órgãos"
          descrição: "Conselho Regional de Engenharia e Agronomia (CREA)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.32.16.20
        classe: NBR.I.Órgão
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Conselhos e órgãos"
          descrição: "Associação Brasileira de Escritórios de Arquitetura (ASBEA)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.32.16.22
        classe: NBR.I.Órgão
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Conselhos e órgãos"
          descrição: "Conselho Federal de Engenharia e Agronomia (CONFEA)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.34
        classe: NBR.I.Publicação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Publicações"
          descrição: "Livros"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.34.10
        classe: NBR.I.Publicação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Publicações"
          descrição: "Livros gerais e introdutórios"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.34.12
        classe: NBR.I.Publicação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Publicações"
          descrição: "Livros de interesse sobre projeto e teoria"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.34.14
        classe: NBR.I.Publicação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Publicações"
          descrição: "Livros de desenho e apresentação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.34.16
        classe: NBR.I.Publicação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Publicações"
          descrição: "Livros sobre história e estilos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.34.18
        classe: NBR.I.Publicação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Publicações"
          descrição: "Livros de ciência e tecnologia da construção"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.34.20
        classe: NBR.I.Publicação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Publicações"
          descrição: "Portfólios de tipos de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.34.22
        classe: NBR.I.Publicação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Publicações"
          descrição: "Portfólios de projetos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.34.24
        classe: NBR.I.Publicação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Publicações"
          descrição: "Portfólios de praticantes"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.36
        classe: NBR.I.Publicação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Publicações"
          descrição: "Periódicos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.38
        classe: NBR.I.Publicação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Publicações"
          descrição: "Jornais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.38.10
        classe: NBR.I.Publicação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Publicações"
          descrição: "Boletins"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.40
        classe: NBR.I.Publicação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Publicações"
          descrição: "Tabelas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.40.10
        classe: NBR.I.Publicação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Publicações"
          descrição: "Tabelas de conversão de medidas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.42
        classe: NBR.I.Publicação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Publicações"
          descrição: "Relatórios"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.42.10
        classe: NBR.I.Publicação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Publicações"
          descrição: "Relatórios de avaliação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.44
        classe: NBR.I.Publicação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Publicações"
          descrição: "Artigos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.46
        classe: NBR.I.Publicação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Publicações"
          descrição: "Listas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.48
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Códigos de edificações"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.48.10
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Códigos internacionais de edificações"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.48.12
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Códigos federais de edificações"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.48.14
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Códigos estaduais de edificações"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.48.16
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Códigos regionais de edificações"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.48.18
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Códigos municipais de edificações"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.50
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Informações legais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.50.10
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Legislação primária"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.50.10.10
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Legislação internacional"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.50.10.12
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Legislação federal"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.50.10.14
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Legislação estadual"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.50.10.16
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Legislação regional"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.50.10.18
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Legislação municipal"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.50.12
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Legislação secundária"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.50.12.10
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Regulamentos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.50.12.12
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Portarias"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.50.12.12.10
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Portarias de zoneamento"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.50.12.14
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Estatuto da empresa"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.50.14
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Legislação de registro de prática profissional"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.50.16
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Jurisprudência"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.50.18
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Documentos legais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.50.20
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Direitos de propriedade intelectual"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.50.20.10
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Patentes"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.50.20.12
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Direitos autorais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.50.20.14
        classe: NBR.I.Legislação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Legislação"
          descrição: "Marcas registradas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.52
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informações econômicas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.52.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Previsões econômicas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.52.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informações financeiras"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.52.12.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Tabelas de hipoteca"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.52.12.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informações sobre impostos imobiliários"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informações de planejamento"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informações de planejamento regional"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.10.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Densidade populacional"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.10.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Risco de incêndio"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.10.12.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Fontes de chamas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.10.12.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Risco de incêndio - probabilidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.10.12.14
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Severidade do incêndio"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados de planejamento da instalação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Planejamento de ocupação da instalação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.10.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Idade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.10.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Sexo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.10.14
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Propriedades do corpo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.10.16
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Grupos de usuários"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.10.18
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Grupos organizacionais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.10.20
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Demografia"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.10.22
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Tipo de ocupação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informações sobre ocupação não humana"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.14
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Questões referentes aos benefícios esperados"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.14.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Questões referentes ao ruído"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.14.10.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Questões referentes ao ruído externo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.14.10.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Questões referentes ao ruído intemo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.14.10.14
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Questões referentes ao impacto causado por ruído"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.14.10.16
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Questões referentes ao ruído de equipamentos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.14.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados de circulação do ar"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.14.12.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados sobre vazamento de ar"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.14.12.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados sobre infiltração de ar"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.14.12.14
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados sobre estanqueidade de ar"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.14.14
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados sobre vazamento de água"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.14.16
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados de condições térmicas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.14.18
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados sobre condensação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.16
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Questões referentes à saúde"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.16.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Higiene"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.16.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Ergonomia"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.16.14
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Necessidades especiais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.18
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Fontes artificiais de calor"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.18.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Calor radiante"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.20
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informações sobre materiais perigosos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.20.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Risco de explosão"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.20.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Toxicidade de materiais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.22
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informação de segurança"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.24
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Segurança contra incêndio"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.24.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados sobre evacuação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.24.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados de prevenção a incêndio"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.24.14
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informações sobre combate ao fogo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.24.16
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informações sobre mitigação de riscos de incêndio"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.26
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informações sobre prevenção contra incêndios"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.28
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informações sobre mitigação de riscos de explosão"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.30
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informações sobre segurança"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.30.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informações sobre segurança externa"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.30.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informações sobre segurança interna"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.32
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Questões sociológicas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.32.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados aduaneiros"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.32.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informações culturais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.34
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Questões referentes à economia"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.12.36
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Requisitos de trabalho"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados de planejamento ambiental"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados de planejamento atmosférico e meteorológico"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.10.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados sobre luz solar"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.10.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Temperatura de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.10.14
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados de precipitação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.10.16
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados de umidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.10.18
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados sobre ventos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.10.20
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informações sobre raios"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.10.22
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados de poluição do ar"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informações de planejamento fisiográfico"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.12.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados da área do terreno"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.12.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados sobre corpos d'água"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.12.14
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados sobre abrigos naturais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.14
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informações de planejamento geológico"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.14.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados sobre atividade sísmica"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.14.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados sobre atividade vulcânica"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.16
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informações sobre planejamento contra poluição"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.16.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados de poluição do ar"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.16.10.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados sobre chuva ácida"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.16.10.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Informações sobre concentração de ozônio"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.16.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados sobre ruído"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.16.12.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados existentes sobre ruído"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.16.12.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Dados sobre ruídos de equipamentos do local"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.18
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Características biológicas do local"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.18.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Microorganismo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.18.10.10
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Mofo - fungo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.18.10.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Fúngico"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.18.10.14
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Bacterial - virai"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.18.12
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Plantas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.18.14
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Infestação por insetos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.18.16
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Ninhos - ataques de pássaros"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.54.14.18.18
        classe: NBR.I.Informação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações relevantes"
          descrição: "Ninhos - infestação por animais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.56
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Informações de vendas/promocionais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.56.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Panfletos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.56.12
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Folhetos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.58
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Imagens"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.58.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Vídeos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.58.12
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Apresentação de slides"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.60
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Mapas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.60.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Mapas do IBGE"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.60.12
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Mapas rodoviários"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.62
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Calendários"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.62.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Calendários organizacionais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.64
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Outros documentos gerais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.64.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Wiki"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.64.12
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Marcadores"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.10.64.14
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Blogs"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Recursos de escritório"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Diretrizes de práticas comerciais de escritório"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.10.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Diretrizes promocionais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.10.12
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Diretrizes de comunicação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.10.14
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Diretrizes legais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.10.14.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Diretrizes contratuais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.10.16
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Diretrizes de seguros"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.10.18
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Diretrizes contábeis"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.10.20
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Diretrizes de relações humanas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.10.20.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Manual do funcionário"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.20
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Diretrizes de práticas profissionais em escritório"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.20.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Diretrizes de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.20.12
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Diretrizes de modelagem"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.20.14
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Diretrizes de documentação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.20.16
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Diretrizes de gestão de qualidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.20.16.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Plano de controle de qualidade para garantia de qualidade (QAQC)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.40
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Documentos-padrão para escritórios"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.40.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Dados promocionais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.40.10.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Informação de página da intemet"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.40.10.12
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Literatura promocional"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.40.12
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Formulários de contratos do escritório"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.40.12.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Anexos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.40.12.12
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Apêndices"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.40.14
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Projeto gráfico"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.40.14.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Logotipos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.40.16
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Formulários do escritório"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.40.16.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Correspondência"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.40.16.12
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Transmissões"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.40.16.14
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Memorandos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.40.16.16
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Relatórios"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.40.16.18
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Faturas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.40.16.20
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Cartões de visita"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.40.16.22
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Envelopes"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.40.16.24
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Registros"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Documentos-modelo do escritório"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Conteúdo dos modelos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Conteúdo gráfico do modelo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.10.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Conteúdo gráfico baseado nas Regras BIM"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.10.10.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Conteúdo paramétrico"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.10.10.12
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Conteúdo não paramétrico"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.10.12
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Conteúdo gráfico baseado em regras geométricas simples"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.10.12.10
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Massas/volumes"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.10.12.12
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Superfícies"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.10.12.14
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Linhas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.10.12.16
        classe: NBR.I.Promocional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações promocionais"
          descrição: "Pontos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Conteúdo das anotações do modelo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.10
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Propriedades"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.10.10
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Esquemas de classificação de objetos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.10.12
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Geometrias de objetos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.10.14
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Quantidades de objetos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.10.16
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Informações geoespaciais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.10.18
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Zonas/ambientes/espaços"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.10.20
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Produtos/materiais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.10.22
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Valores calculados"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.10.24
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Dados de custo unitária"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.10.26
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Referências"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.12
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Identificações"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.12.10
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Identificações de setores"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.12.12
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Identificações de elementos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.12.14
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Identificações de materiais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.12.16
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Identificações de atividades"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.14
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Anotações"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.14.10
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Arquivo de notas gerais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.14.12
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Arquivo de notas sobre materiais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.16
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Símbolos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.16.10
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Grades horizontais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.16.12
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Níveis verticais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.16.14
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Notas explicativas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.16.16
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Cortes"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.10.12.16.18
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Símbolos indicativos de vistas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Visualizações dos modelos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.10
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Visualizações gráficas do modelo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.10.10
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Visualizações em 3D"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.10.10.10
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Diagramas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.10.10.12
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Axonomelrias"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.10.10.14
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Perspectivas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.10.10.16
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Visualizações renderizadas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.10.10.18
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Animações"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.10.12
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Visualizações horizontais em 2D"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.10.12.10
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Plantas de implantação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.10.12.12
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Plantas baixas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.10.12.14
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Visualizações detalhadas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.10.12.16
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Detalhe(s)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.10.14
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Visualizações verticais em 2D"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.10.14.10
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Seções/elevações da construção/terreno"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.10.14.12
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Seçõeslelevações dos elementos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.10.14.14
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Detalhes"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.12
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Relatórios não gráficos do modelo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.12.10
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Tabelas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.12.10.10
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Folha índice"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.12.10.12
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Tabelas de áreas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.12.10.14
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Tabelas de elementos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.12.10.16
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Tabelas de materiais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.12.10.18
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Tabelas de notas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.12.10.20
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Registro de revisões"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.12.12
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Legendas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.12.12.12.10
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Esquemas de cor"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.14
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Folhas-padrão"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.14.10
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Blocos de título"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.14.10.10
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Blocos de título de painel de imagem"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.14.10.12
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Blocos de título de apresentação de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.14.10.14
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Blocos de desenhos do contrato"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.14.12
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Vistas dos modelos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.14.14
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Legendas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.60.14.16
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Tabelas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.80
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Elementos-padrão da corporação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.80.10
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Cronogramas-padrão da corporação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.80.12
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Especificações-padrão da corporação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.80.14
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Desenhos-padrão da corporação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.80.14.10
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Detalhes-padrão da corporação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.80.16
        classe: NBR.I.Modelo.BIM
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Informações de modelo BIM"
          descrição: "Calendários-padrão da corporação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.86
        classe: NBR.I.Financeira
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Gestão financeira"
          descrição: "Documentos-padrão de gestão financeira da corporação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.86.10
        classe: NBR.I.Financeira
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Gestão financeira"
          descrição: "Fichas de controle de tempo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.86.12
        classe: NBR.I.Financeira
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Gestão financeira"
          descrição: "Fluxo de caixa/receita/despesas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.86.14
        classe: NBR.I.Financeira
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Gestão financeira"
          descrição: "Ativos/passivos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.86.16
        classe: NBR.I.Financeira
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Gestão financeira"
          descrição: "Receita bruta"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.86.18
        classe: NBR.I.Financeira
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Gestão financeira"
          descrição: "Multiplicadores de projeto/ponto de equilíbrio/lucros"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.86.20
        classe: NBR.I.Financeira
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Gestão financeira"
          descrição: "Orçamentos de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.86.20.10
        classe: NBR.I.Financeira
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Gestão financeira"
          descrição: "Mão de obra direta por disciplina"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.86.20.12
        classe: NBR.I.Financeira
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Gestão financeira"
          descrição: "Despesas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.86.20.14
        classe: NBR.I.Financeira
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Gestão financeira"
          descrição: "Despesas com consultores"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.86.20.16
        classe: NBR.I.Financeira
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Gestão financeira"
          descrição: "Contingências"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.60.90
        classe: NBR.I.Financeira
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Gestão financeira"
          descrição: "Outros recursos da corporação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80
        classe: NBR.I.Financeira
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Gestão financeira"
          descrição: "Dados do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.10
        classe: NBR.I.Financeira
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Gestão financeira"
          descrição: "Identificações do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.10.10
        classe: NBR.I.Financeira
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Gestão financeira"
          descrição: "Nome do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.10.12
        classe: NBR.I.Financeira
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Gestão financeira"
          descrição: "Número do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.10.14
        classe: NBR.I.Financeira
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Gestão financeira"
          descrição: "Localização do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.10.14.10
        classe: NBR.I.Financeira
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Gestão financeira"
          descrição: "Localização geográfica"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.10.14.12
        classe: NBR.I.Financeira
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Gestão financeira"
          descrição: "Endereço - rua"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.10.14.14
        classe: NBR.I.Financeira
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Gestão financeira"
          descrição: "Descrição legal"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.14
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Dados para transferência de imóvel"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.14.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Escrituras"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.14.12
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Aluguéis"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.14.14
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Comodatos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.14.16
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Arrendamentos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.14.18
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Convénios"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.14.20
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Direitos de servidão"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.16
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Dados imobiliários"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.16.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Avaliações imobiliárias"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.16.12
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Levantamentos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.16.14
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Estudos de potencial"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Dados de gestão de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Solicitações de propostas para o projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.12
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Propostas para o projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.12.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Descrição dos serviços"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.14
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Cronogramas do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.14.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Cronograma/plano de trabalho do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.16
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Finanças do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.16.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Análise proforma"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.16.12
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Requisitos do credor"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.16.14
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Consultoria para arrendamento mercantil"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Dados de taxas/despesas do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Ficha de trabalho de honorários de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.12
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Relatórios contábeis"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.12.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Relatórios de avanço/progressão"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.12.12
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Relatórios de cobrança"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.12.14
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Relatórios de mão de obra não cobrada"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.12.16
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Relatórios de despesas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.12.18
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Estimativa para terminar (EPT - ETC)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.12.20
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Estimativa no término (ENT - EAC)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.12.22
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Percentual completo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.12.24
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Calendário de faturamento/pagamento"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.12.26
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Contas a receber em aberto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.14
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Pedidos/faturas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.14.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Faturas do proprietário/cliente"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.14.12
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Pedido de compra"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.14.14
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Faturas do consultor"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.14.16
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Nota fiscal"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.14.18
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Faturas do fomecedor"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.14.20
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Recibo de pagamento"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.14.22
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Recibo de pagamento de autônomo (RPA)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.16
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Despesas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.16.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Despesas reembolsáveis"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.16.12
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Despesas não reembolsáveis"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.18.18
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Códigos das etapas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.20
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Contratos do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.20.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Esclarecimentos sobre o escopo do trabalho/lista de itens"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.20.12
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Condições gerais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.20.12.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Condições suplementares"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.20.14
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Método de entrega do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.20.14.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Plano de execução BIM"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.20.16
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Contrato de sociedade de múltiplas partes"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.20.16.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Contrato de sociedade de propósito específico"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.20.18
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Contratos bilaterais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.20.18.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Proprietário/projetista"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.20.18.12
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Projetista/consultores"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.20.18.14
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Proprietário/consultores"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.20.20
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Autorização para procedimento"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.20.20.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Projetista principal"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.20.20.12
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Consultores"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.22
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Dados da equipe de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.22.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Diretório da equipe"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.22.12
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Gráfico organizacional"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Informações gerais do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Ficha de resumo do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24.12
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Descrição/perfil do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24.14
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Histórico do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24.16
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Formulários-mestre do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24.16.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Listas de verificação de QAQC/TQM"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24.16.12
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Metadados"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24.18
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Listas de mala direta"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24.20
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Informações de marketing"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24.20.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Relato de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24.20.12
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Liberação/aprovações do proprietário"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24.20.14
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Material promocional"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24.20.16
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Imagens de marketing"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24.20.16.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Fotografias"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24.20.16.12
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Vídeos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24.20.16.14
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Apresentações virtuais de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24.20.16.16
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Animações"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24.20.18
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Publicações na mídia"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24.20.18.10
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Comunicados à imprensa"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24.20.18.12
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Publicação em revistas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.24.20.20
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Prêmios de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.26.26
        classe: NBR.I.Transferência.Imobiliária
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados transferência de imóvel"
          descrição: "Gestão de informações do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.30
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Comunicações do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.30.10
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Agenda"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.30.12
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Atas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.30.12.10
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Audiências"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.30.12.12
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Conferências"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.30.12.14
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Reuniões"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.30.12.16
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Telefone"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.30.14
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Itens de tomada de ação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.30.16
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "E-mail"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.30.18
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Transmissões"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.30.20
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Fax"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.30.22
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Correspondência"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.30.24
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Memorandos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.30.26
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Orientações / avisos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.44
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Dados do escopo do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.44.10
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Levantamentos de quantidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.44.12
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Tabelas de quantidades da área do escopo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.44.14
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Tabelas de quantidades da elementos do escopo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.44.16
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Tabelas de resultados do trabalho do escopo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.66
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Informações de custo do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.66.10
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Dados de orçamento do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.66.10.10
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Custos unitários da área"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.66.10.12
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Análises orçamentárias baseadas na área"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.66.12
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Dados de estimativa de custos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.66.12.10
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Estimativas de custo com base em elementos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.66.12.12
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Estimativas de custa com base nos resultados dos trabalhos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.66.12.14
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Preços unitários dos elementos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.66.12.16
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Preços unitários dos materiais/elementos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.66.14
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Preço máximo garantido"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.66.14.10
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Referências iniciais de produção"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.66.14.12
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Referências revisadas de produção"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.66.16
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Análises de desempenho de custo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.67.16.10
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Análises de custo de ciclo de vida útil"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.67.16.12
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Relatórios sobre aumentos e reduções de custo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.67.16.14
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Mudanças no projeto decorrentes de engenharia de valor"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.67.18
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Dados de compra/licitação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.67.18.10
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Tabulação da licitação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.67.18.12
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Propostas de subempreiteiros"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.67.18.14
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Propostas de fornecedores de materiais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Dados da condição atual do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.10
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Dados de transporte no canteiro e área no entorno"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.10.10
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Transporte público"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.10.12
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Estudos de tráfego de veículos particulares"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.10.14
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Informações sobre veículos de serviço"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.10.16
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Informações sobre veículos de emergência"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.10.18
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Densidade do tráfego veicular"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.12
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Informações de planejamento sobre o terreno"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.12.10
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Informações de planejamento do uso do solo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.12.12
        classe: NBR.I.Comunicação.Projetual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Comunicações de projeto"
          descrição: "Informações de zoneamento"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.14
        classe: NBR.I.Situação.Ambiental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Dados ambientais existentes"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.14.10
        classe: NBR.I.Situação.Ambiental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Características atmosféricas e meteorológicas do local"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.14.10.10
        classe: NBR.I.Situação.Ambiental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Incidência solar na localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.14.10.12
        classe: NBR.I.Situação.Ambiental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Temperatura na localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.14.10.14
        classe: NBR.I.Situação.Ambiental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Precipitação na localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.14.10.16
        classe: NBR.I.Situação.Ambiental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Umidade na localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.14.10.18
        classe: NBR.I.Situação.Ambiental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Ventos na localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.14.10.20
        classe: NBR.I.Situação.Ambiental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Iluminação na localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.14.10.22
        classe: NBR.I.Situação.Ambiental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Poluição do ar na localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.14.12
        classe: NBR.I.Situação.Ambiental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Características geológicas da localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.14.12.10
        classe: NBR.I.Situação.Ambiental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Atividade sísmica na localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.14.12.12
        classe: NBR.I.Situação.Ambiental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Atividade vulcânica na localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.16
        classe: NBR.I.Localidade
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Dados existentes sobre a localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.16.10
        classe: NBR.I.Localidade
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Informações legais da localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.16.10.10
        classe: NBR.I.Localidade
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Descrição legal: limites da propriedade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.16.12
        classe: NBR.I.Localidade
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Imagens existentes da localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.16.12.10
        classe: NBR.I.Localidade
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Fotografias da localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.16.14
        classe: NBR.I.Localidade
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Levantamentos arqueológicos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.16.16
        classe: NBR.I.Localidade
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Dados geofísicos da localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.16.16.10
        classe: NBR.I.Localidade
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Levantamento topográfico/medições da localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.16.16.12
        classe: NBR.I.Localidade
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Dados topográficos da localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.16.16.14
        classe: NBR.I.Localidade
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Dados fisiográficos da localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.16.16.16
        classe: NBR.I.Localidade
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Melhorias existentes na localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.16.16.18
        classe: NBR.I.Localidade
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Dados sobre utilitários da localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.16.20
        classe: NBR.I.Localidade
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Dados geotécnicos da localidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.16.20.10
        classe: NBR.I.Localidade
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Relatório de solos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.16.22
        classe: NBR.I.Localidade
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Dados de avaliação ambiental"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.16.22.10
        classe: NBR.I.Localidade
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Dados sobre materiais existentes"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.16.22.12
        classe: NBR.I.Localidade
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Dados sobre materiais perigosos existentes"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.16.24
        classe: NBR.I.Localidade
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Dados de impactos ambientais gerados pela ação do homem"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.16.26
        classe: NBR.I.Localidade
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Dados de impactos biológicos (não gerados pela ação do homem)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.16.28
        classe: NBR.I.Localidade
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Relatórios sobre condições existentes"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.18
        classe: NBR.I.Instalação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Informações existentes sobre a instalação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.18.10
        classe: NBR.I.Instalação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Imagens existentes da instalação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.18.10.10
        classe: NBR.I.Instalação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Fotografias de condições existentes"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.18.12
        classe: NBR.I.Instalação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Documentação existente da instalação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.18.12.10
        classe: NBR.I.Instalação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Desenhos sobre condições existentes"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.18.12.12
        classe: NBR.I.Instalação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Especificações de melhorias existentes"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.18.14
        classe: NBR.I.Instalação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Levantamentos existentes da instalação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.18.14.10
        classe: NBR.I.Instalação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Documentos de medições da instalação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.18.14.12
        classe: NBR.I.Instalação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Relatórios de avaliação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.18.14.14
        classe: NBR.I.Instalação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Levantamentos de elementos existentes"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.18.14.16
        classe: NBR.I.Instalação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Levantamentos de materiais existentes"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.18.14.16.10
        classe: NBR.I.Instalação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Levantamentos de materiais perigosos existentes"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.80.18.16
        classe: NBR.I.Instalação
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de situação ambiental"
          descrição: "Dados históricos da instalação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.86
        classe: NBR.I.Projeto
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Modelos de informações do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.86.10
        classe: NBR.I.Projeto
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Modelos compostos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.86.10.10
        classe: NBR.I.Projeto
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Modelagem nativa/formatos nativos de arquivos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.86.10.12
        classe: NBR.I.Projeto
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Modelagem não nativa/formatos não nativos de arquivos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.86.12
        classe: NBR.I.Projeto
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Modelos analíticos/conjuntos de trabalho"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.86.12.10
        classe: NBR.I.Projeto
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Modelos baseados em desempenho"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.86.12.10.10
        classe: NBR.I.Projeto
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Modelos de utilização do local"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.86.12.10.12
        classe: NBR.I.Projeto
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Modelos de impacto solar"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.86.12.12
        classe: NBR.I.Projeto
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Modelos baseados em custo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.86.12.12.10
        classe: NBR.I.Projeto
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Modelos financeiros"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.86.12.12.12
        classe: NBR.I.Projeto
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Modelos de custos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.86.12.12.14
        classe: NBR.I.Projeto
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Modelos energéticos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.86.12.12.16
        classe: NBR.I.Projeto
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Modelos de ciclo de vida útil"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.86.12.14
        classe: NBR.I.Projeto
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Modelos baseados no tempo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.86.12.14.10
        classe: NBR.I.Projeto
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Modelos da sequência de construção"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.86.12.14.12
        classe: NBR.I.Projeto
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Modelos de construção temporária"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.86.14
        classe: NBR.I.Projeto
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Projeto auxiliado por computador (CAD)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.86.14.10
        classe: NBR.I.Projeto
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Conjuntos de desenhos compostos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.86.14.12
        classe: NBR.I.Projeto
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Conjuntos de desenhos de disciplina"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Documentação do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Informações preliminares de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10.10
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Estudos de viabilidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10.12
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Normas de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10.12.10
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Normas de projeto sustentável"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10.14
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Dados programáticos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10.14.10
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Diretrizes/requisitos do proprietário"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10.14.12
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Metas do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10.14.14
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Matriz de requisitas do programa"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10.14.16
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Notas preliminares de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10.14.18
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Programação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10.16
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Imagens fotográficas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10.18
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Revisões preliminares de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10.18.10
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Revisão de zoneamento"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10.20
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Critérios para definição de elementos/montagem sistemas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10.20.10
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Elementos/montagem/sistemas considerados"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10.20.12
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Elementos/montagem/sistemas escolhidos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10.22
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Critérios para definição de produtos/materiais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10.22.10
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Materiais considerados"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10.22.12
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Materiais escolhidos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10.24
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Relatórios/estudos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.10.24.10
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Estudos de acessibilidade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Documentação de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.10
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Programação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.12
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Esboços de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.12.10
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Esboços compostos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.12.12
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Esboços em 3D"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.12.14
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Esboços de planta"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.12.16
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Esboços de elevação/seção"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.14
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Ilustrações - renderizações e animações"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.14.10
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Ilustrações feitas à mão"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.14.12
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Ilustrações/renderizações geradas por software"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.14.12.10
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Animações"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.16
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Modelos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.16.10
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Modelos feitos à mão"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.16.12
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Modelos produzidos em impressora 3D"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.18
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Desenhos de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.18.10
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Desenhos compostos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.18.12
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Desenhos tridimensionais/3D"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.18.14
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Desenhos de plantas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.18.16
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Desenhos de elevação/seção"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.20
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Conjuntos de desenhos da documentação do projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.20.10
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Conjuntos de marcos de etapas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.20.12
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Apresentações"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.20.14
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Submissões para concurso de projetos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.22
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Especificações de definição de escopo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.22.10
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Descrições preliminares de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.22.12
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Resumo de resultados do trabalho"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.24
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Revisões de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.24.10
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Documentos de propriedade"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.24.12
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Análises de códigos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.12.26
        classe: NBR.I.Documental
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de projeto"
          descrição: "Digitalizações"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Documentação de contrato"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.10
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Acordos / contratos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.10.10
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Contrato com valor estipulado (contrato principal único)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.10.12
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Contrato com valor estipulado (múltiplos contratos)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.10.14
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Contrato de gerenciamento da construção (contrato principal único)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.10.16
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Contrato de gerenciamento da construção (múltiplos contratos)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.10.18
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Contrato de custos + honorários (contrato principal único)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.10.20
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Contrato de custos + honorários (múltiplos contratos)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.10.22
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Contrato de preço unitário (contrato principal único)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.10.24
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Contrato de preço unitário (múltiplos contratos)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.10.26
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Contrato de projeto e construção (contrato principal único)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.10.28
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Contrato de projeto e construção (múltiplos contratos)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.10.30
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Contrato de compra / aquisição"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.10.32
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Contrato de execução"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.10.60
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Contrato integrado de entrega de projeto (IPD)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.12
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Arquivos/visualizações de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.12.10
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Visualizações em 3D"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.12.10.10
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Diagramas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.12.10.12
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Axonometria"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.12.10.14
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Perspectivas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.12.14
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Vistas horizontais em 2D"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.12.14.10
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Plantas do local"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.12.14.12
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Plantas baixas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.12.14.14
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Vistas de larga escala em planta"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.12.14.16
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Detalhes de plantas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.12.16
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Vistas verticais em 2D"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.12.16.10
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Seção/elevações de construção do local"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.12.16.12
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Seção/elevações dos elementos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.12.16.14
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Detalhes verticais"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.14
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Fichas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.14.10
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Índice de fichas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.14.12
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Fichas de acabamentos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.14.14
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Fichas de trabalhos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.16
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Conjuntos de documentos e desenhos do contrato"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.16.10
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Conjunto de desenhos - Roteiro de desenhos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.16.12
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Conjuntos de desenhos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.16.12.10
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Documentação fotográfica"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.18
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Manuais de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.18.10
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Requisitos de proposta e contrato"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.18.12
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Especificações técnicas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.18.14
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Tabelas de materiais/elementos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.18.16
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Manual de detalhes"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.20
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Modificações"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.20.10
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Adendos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.20.10.10
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Esclarecimentos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.20.10.12
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Pequenas alterações do trabalho"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.20.12
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Ordens de mudança"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.20.12.10
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Mudanças no valor total do contrato"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.20.12.12
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Mudanças no tempo do contrato"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.20.14
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Diretrizes para alterações na construção"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.20.16
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Desenhos complementares"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.14.20.16.10
        classe: NBR.I.Contratual
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de contrato"
          descrição: "Registro de desenhos complementares"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.16
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Dados de aquisições e compras"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.16.10
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Solicitação de qualificações"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.16.12
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Solicitações de propostas em licitação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.16.12.10
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Anúncios para propostas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.16.12.12
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Instruções para licitantes e proponentes"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.16.12.14
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Especificações para licitação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.16.12.16
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Registros diários de licitante"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.16.12.18
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Índice de desenhos na licitação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.16.12.20
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Altemativas/opções"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.16.14
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Solicitações de esclarecimentos (RFC)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.16.14.10
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Registros de solicitações de esclarecimentos (RFC)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.16.16
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Solicitações de aprovação prévia"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.16.16.10
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Procedimentos para aprovação prévia"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.16.18
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Adendos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.16.20
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Conferências pré-licitação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.16.22
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Propostas para licitação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.16.22.10
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Tabulação da licitação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.16.24
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Garantias"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Informações da construção"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.10
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Notificação para procedimento"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.12
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Cronogramas de construção"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.12.10
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Cronogramas de submissão"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.14
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Solicitações de substituição"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.16
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Solicitações de informação (RFI)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.16.10
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Registros de solicitações de informação (RFI)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.18
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Solicitações de aprovações/submissões"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.18.10
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Registros de solicitações de aprovações/ submissões"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.18.12
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Fichas de dados de segurança dos materiais (MSDS)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.20
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Solicitações de mudança (RFC)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.20.10
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Registros de solicitações de mudança (RFC)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.22
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Diretrizes de mudança"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.22.10
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Registros de diretrizes de mudança"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.24
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Autorizações de mudança"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.26
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Solicitações de alteração de projetos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.28
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Mudanças do valor total do contrato/tempo do contrato"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.28.10
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Registro de solicitações de alteração de projetos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.30
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Autorizações de pagamento de abono/adicional"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.32
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Autorizações de pagamento"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.32.10
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Programação de valores"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.32.12
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Registro de pagamentos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.32.14
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Esboços de autorizações de pagamento"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.32.16
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Autorizações de pagamento aprovadas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.34
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Relatórios de campo"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.34.10
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Relatórios especiais de inspeção"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.36
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Relatórios de métodos de ensaio"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.38
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Registro fotográfico da construção"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.38.10
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Imagens de câmeras conectadas à intemet"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.40
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Medidas reais executadas na obra (as-built)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.42
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Dados sobre técnica de construção"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.44
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Garantias"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.18.46
        classe: NBR.I.Aquisição
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de aquisições"
          descrição: "Licenças/permissões"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.20
        classe: NBR.I.Conclusão
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de conclusão"
          descrição: "Informações de conclusão"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.20.10
        classe: NBR.I.Conclusão
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de conclusão"
          descrição: "Listas de requisitos para conclusão"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.20.10.10
        classe: NBR.I.Conclusão
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de conclusão"
          descrição: "Submissões para conclusão"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.20.12
        classe: NBR.I.Conclusão
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de conclusão"
          descrição: "Certidão de aceite de trabalho"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.20.12.10
        classe: NBR.I.Conclusão
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de conclusão"
          descrição: "Listas de pendências"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.20.14
        classe: NBR.I.Conclusão
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de conclusão"
          descrição: "Certidões de ocupação (Habite-se)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.20.14.10
        classe: NBR.I.Conclusão
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de conclusão"
          descrição: "Certidões de ocupação temporária"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.20.16
        classe: NBR.I.Conclusão
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de conclusão"
          descrição: "Notificação de conclusão definitiva"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.20.18
        classe: NBR.I.Conclusão
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de conclusão"
          descrição: "Registro de documentos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.20.18.10
        classe: NBR.I.Conclusão
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de conclusão"
          descrição: "Registro de desenhos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.20.18.12
        classe: NBR.I.Conclusão
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de conclusão"
          descrição: "Registro de manual de projeto"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.20.18.14
        classe: NBR.I.Conclusão
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de conclusão"
          descrição: "Registro de alteração de documentos"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.20.20
        classe: NBR.I.Conclusão
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de conclusão"
          descrição: "Evidências fotográficas do projeto concluído"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.20.24
        classe: NBR.I.Conclusão
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de conclusão"
          descrição: "Revisões pós-construção"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.22
        classe: NBR.I.Mudança
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de mudanças"
          descrição: "Coordenação para mudança física"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.22.10
        classe: NBR.I.Mudança
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de mudanças"
          descrição: "Calendário de mudança física"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.22.12
        classe: NBR.I.Mudança
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de mudanças"
          descrição: "Plano de coordenação de mudança física"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.24
        classe: NBR.I.Mudança
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de mudanças"
          descrição: "Demandas de construção"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.24.10
        classe: NBR.I.Mudança
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de mudanças"
          descrição: "Comunicações da companhia seguradora"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.24.12
        classe: NBR.I.Mudança
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de mudanças"
          descrição: "Problemas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.24.14
        classe: NBR.I.Mudança
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de mudanças"
          descrição: "Demandas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.24.14.10
        classe: NBR.I.Mudança
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de mudanças"
          descrição: "Registro de demandas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.24.16
        classe: NBR.I.Mudança
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados de mudanças"
          descrição: "Consultoria em demandas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.26
        classe: NBR.I.Operacional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados operacionais"
          descrição: "Dados de operação da instalação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.26.10
        classe: NBR.I.Operacional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados operacionais"
          descrição: "Banco de dados de gestão de instalações"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.26.10.10
        classe: NBR.I.Operacional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados operacionais"
          descrição: "Informações gráficas básicas"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.26.10.12
        classe: NBR.I.Operacional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados operacionais"
          descrição: "Atributos de dados"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.26.12
        classe: NBR.I.Operacional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados operacionais"
          descrição: "Manuais de operação & manutenção (O&M)"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.26.14
        classe: NBR.I.Operacional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados operacionais"
          descrição: "Materiais de instrução e capacitação"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

    - Indivíduo:
        nome: 5I.80.90.26.16
        classe: NBR.I.Operacional
        Fatos:
          é.pertencente.a: "5I.Parte7"
          norma: "NBR 15.965"
          parte: "Parte 7"
          tema: "Informação Documental"
          subtema: "Dados operacionais"
          descrição: "Registros de manutenção"
          categoria.revit: "[ builtInCategory de revit associada ]"
          arquivo.revit: "nome_do_arquivo.rvt"
          versão.revit: "2026,1"
          classe.ifc: "[ Colocar Classe IFC associada ]"
          arquivo.ifc: "nome_do_arquivo.ifc"
          versão.ifc: "IFC4X3_ADD2"

---
