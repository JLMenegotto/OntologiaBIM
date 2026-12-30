---
type: Metalica
título: Arquivo de consulta do tema Metalica
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 30/12/2026 15:22:39
---
```yaml

Ontologia:
  Informação:
          DataHora: "30/12/2026 15:02:49"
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
        nome: BR_NACIONAL
        classe: De.Especificação.BR
        Fatos:
          descrição: "Conteiner principal da Especificação mínima de requisitos BIM para projetos da administração publica (Em desenvolvimento)."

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
