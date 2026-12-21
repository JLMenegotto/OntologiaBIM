---
type: IDS_BR
título: Arquivo de consulta do tema IDS_BR
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 21/12/2026 17:28:17
---
```yaml

Ontologia:
  Informação:
          DataHora: "21/12/2026 17:27:20"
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

    - Indivíduo:
        nome: BR_Req_de_Cobertura
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação das Coberturas e Telhados do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Cobertura"
          ids.nome: "BIM_BR - BR_Req_de_Cobertura"
          req.instrução: "Conteiner de especificação das Coberturas e Telhados do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_Escada
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação das Escadas do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSTAIR"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Escada"
          ids.nome: "BIM_BR - BR_Req_de_Escada"
          req.instrução: "Conteiner de especificação das Escadas do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_Forro
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação dos Forror do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Forro"
          ids.nome: "BIM_BR - BR_Req_de_Forro"
          req.instrução: "Conteiner de especificação dos Forror do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_GuardaC
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação dos Guarda-Corpos do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAILING"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_GuardaC"
          ids.nome: "BIM_BR - BR_Req_de_GuardaC"
          req.instrução: "Conteiner de especificação dos Guarda-Corpos do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_Janela
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação das Janelas do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWINDOW"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Janela"
          ids.nome: "BIM_BR - BR_Req_de_Janela"
          req.instrução: "Conteiner de especificação das Janelas do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_Porta
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação das Portas do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOOR"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Porta"
          ids.nome: "BIM_BR - BR_Req_de_Porta"
          req.instrução: "Conteiner de especificação das Portas do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_Rampa
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação das Rampas do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCRAMP"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Rampa"
          ids.nome: "BIM_BR - BR_Req_de_Rampa"
          req.instrução: "Conteiner de especificação das Rampas do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_Acab
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação dos Acabamentos do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Acab"
          ids.nome: "BIM_BR - BR_Req_de_Acab"
          req.instrução: "Conteiner de especificação dos Acabamentos do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_AcabPiso
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação dos Acabamentos de Pisos do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOVERING"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_AcabPiso"
          ids.nome: "BIM_BR - BR_Req_de_AcabPiso"
          req.instrução: "Conteiner de especificação dos Acabamentos de Pisos do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_Armadura
        classe: BR.Estrutura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação das Armaduras estruturais do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCREINFORCINGBAR"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Armadura"
          ids.nome: "BIM_BR - BR_Req_de_Armadura"
          req.instrução: "Conteiner de especificação das Armaduras estruturais do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_Estaca
        classe: BR.Estrutura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação das Estacas estruturais do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPILE"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Estaca"
          ids.nome: "BIM_BR - BR_Req_de_Estaca"
          req.instrução: "Conteiner de especificação das Estacas estruturais do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_Fundação
        classe: BR.Estrutura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação das Fundações diretas estruturais do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFOOTING"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Fundação"
          ids.nome: "BIM_BR - BR_Req_de_Fundação"
          req.instrução: "Conteiner de especificação das Fundações diretas estruturais do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_Laje
        classe: BR.Estrutura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação das Lajes estruturais do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSLAB"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Laje"
          ids.nome: "BIM_BR - BR_Req_de_Laje"
          req.instrução: "Conteiner de especificação das Lajes estruturais do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_ParedeE
        classe: BR.Estrutura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação das Paredes estruturais do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_ParedeE"
          ids.nome: "BIM_BR - BR_Req_de_ParedeE"
          req.instrução: "Conteiner de especificação das Paredes estruturais do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_Pilar
        classe: BR.Estrutura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação de Pilares estruturais do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCOLUMN"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Pilar"
          ids.nome: "BIM_BR - BR_Req_de_Pilar"
          req.instrução: "Conteiner de especificação de Pilares estruturais do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_Viga
        classe: BR.Estrutura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação das Vigas estruturais do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBEAM"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Viga"
          ids.nome: "BIM_BR - BR_Req_de_Viga"
          req.instrução: "Conteiner de especificação das Vigas estruturais do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_AVA_Term
        classe: BR.Instalação
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação das Terminais de Avac do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCAIRTERMINAL"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_AVA_Term"
          ids.nome: "BIM_BR - BR_Req_de_AVA_Term"
          req.instrução: "Conteiner de especificação das Terminais de Avac do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_AVA_Duto
        classe: BR.Instalação
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação de Dutos de Avac do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDUCTSEGMENT"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_AVA_Duto"
          ids.nome: "BIM_BR - BR_Req_de_AVA_Duto"
          req.instrução: "Conteiner de especificação de Dutos de Avac do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_AVA_Equi
        classe: BR.Instalação
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação das Equipamentos de Avac do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCUNITARYEQUIPMENT"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_AVA_Equi"
          ids.nome: "BIM_BR - BR_Req_de_AVA_Equi"
          req.instrução: "Conteiner de especificação das Equipamentos de Avac do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_ELE_Circ
        classe: BR.Instalação
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação de Circuitos elétricos do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCABLESEGMENT"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_ELE_Circ"
          ids.nome: "BIM_BR - BR_Req_de_ELE_Circ"
          req.instrução: "Conteiner de especificação de Circuitos elétricos do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_ELE_Disj
        classe: BR.Instalação
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação de Disjuntores elétricos do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROTECTIVEDEVICE"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_ELE_Disj"
          ids.nome: "BIM_BR - BR_Req_de_ELE_Disj"
          req.instrução: "Conteiner de especificação de Disjuntores elétricos do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_ELE_Duto
        classe: BR.Instalação
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação de Eletrodutos e Eletrocalhas do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCCABLECARRIERSEGMENT"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_ELE_Duto"
          ids.nome: "BIM_BR - BR_Req_de_ELE_Duto"
          req.instrução: "Conteiner de especificação de Eletrodutos e Eletrocalhas do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_ELE_Inter
        classe: BR.Instalação
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação de Interruptores elétricos do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSWITCHINGDEVICE"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_ELE_Inter"
          ids.nome: "BIM_BR - BR_Req_de_ELE_Inter"
          req.instrução: "Conteiner de especificação de Interruptores elétricos do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_ELE_Quad
        classe: BR.Instalação
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação de Quadros elétricos do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCELECTRICDISTRIBUTIONBOARD"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_ELE_Quad"
          ids.nome: "BIM_BR - BR_Req_de_ELE_Quad"
          req.instrução: "Conteiner de especificação de Quadros elétricos do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_ELE_Toma
        classe: BR.Instalação
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação de Tomadas de elétrica do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCOUTLET"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_ELE_Toma"
          ids.nome: "BIM_BR - BR_Req_de_ELE_Toma"
          req.instrução: "Conteiner de especificação de Tomadas de elétrica do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_ESG_Eqsa
        classe: BR.Instalação
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação das Equipamento sanitários do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSANITARYTERMINAL"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_ESG_Eqsa"
          ids.nome: "BIM_BR - BR_Req_de_ESG_Eqsa"
          req.instrução: "Conteiner de especificação das Equipamento sanitários do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_ESG_Caix
        classe: BR.Instalação
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação das Caixas de esgoto do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDISTRIBUTIONCHAMBERELEMENT"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_ESG_Caix"
          ids.nome: "BIM_BR - BR_Req_de_ESG_Caix"
          req.instrução: "Conteiner de especificação das Caixas de esgoto do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_ESG_Tubo
        classe: BR.Instalação
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação das Tubulações de esgoto do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPIPESEGMENT"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_ESG_Tubo"
          ids.nome: "BIM_BR - BR_Req_de_ESG_Tubo"
          req.instrução: "Conteiner de especificação das Tubulações de esgoto do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_Conexão
        classe: BR.Instalação
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação das Conexões hidráulicas do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPIPEFITTING"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Conexão"
          ids.nome: "BIM_BR - BR_Req_de_Conexão"
          req.instrução: "Conteiner de especificação das Conexões hidráulicas do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_Válvula
        classe: BR.Instalação
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação de Válvulas e registros de hidráulica do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCVALVE"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Válvula"
          ids.nome: "BIM_BR - BR_Req_de_Válvula"
          req.instrução: "Conteiner de especificação de Válvulas e registros de hidráulica do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_Reserva
        classe: BR.Instalação
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação de Reservatórios de água do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCTANK"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Reserva"
          ids.nome: "BIM_BR - BR_Req_de_Reserva"
          req.instrução: "Conteiner de especificação de Reservatórios de água do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_Tubo
        classe: BR.Instalação
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação de Tubulação hidráulica do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPIPESEGMENT"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Tubo"
          ids.nome: "BIM_BR - BR_Req_de_Tubo"
          req.instrução: "Conteiner de especificação de Tubulação hidráulica do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_Lumi
        classe: BR.Luminotécnica
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação de Luminotécnica do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCLIGHTFIXTURE"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Lumi"
          ids.nome: "BIM_BR - BR_Req_de_Lumi"
          req.instrução: "Conteiner de especificação de Luminotécnica do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_INC_Comb
        classe: BR.Incêndio
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação de Combate a incêndio do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCFIRESUPPRESSIONTERMINAL"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_INC_Comb"
          ids.nome: "BIM_BR - BR_Req_de_INC_Comb"
          req.instrução: "Conteiner de especificação de Combate a incêndio do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_INC_Detec
        classe: BR.Incêndio
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação de Detetores de Incêndio do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "[ IFCSENSOR : IFCALARM : IFCALARM ]"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_INC_Detec"
          ids.nome: "BIM_BR - BR_Req_de_INC_Detec"
          req.instrução: "Conteiner de especificação de Detetores de Incêndio do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_PRO_SPDA
        classe: BR.Prot.Atmosférica
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação de Proteção de descargas atmosféricas do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "[ IFCCABLESEGMENT : IFCJUNCTIONBOX ]"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_PRO_SPDA"
          ids.nome: "BIM_BR - BR_Req_de_PRO_SPDA"
          req.instrução: "Conteiner de especificação de Proteção de descargas atmosféricas do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: BR_Req_de_Projeto
        classe: BR.Projetual
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação Geral com dados do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Projeto"
          ids.nome: "BIM_BR - BR_Req_de_Projeto"
          req.instrução: "Conteiner de especificação Geral com dados do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: RQ_PRO_001
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: C-01 - Objeto: Projeto - Requisito: Identificador CIPI"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_001"
          ids.nome: "BIM_BR - RQ_PRO_001"
          req.instrução: "Em Fase: F0 - Código: C-01 - Objeto: Projeto - Requisito: Identificador CIPI"
          req.pset: "CPset_DadosProjeto"
          req.propriedade.nome: "CIPI"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Regex [0-9]+"

    - Indivíduo:
        nome: RQ_PRO_002
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F1 - Código: C-01 - Objeto: Projeto - Requisito: Identificador CIPI"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_002"
          ids.nome: "BIM_BR - RQ_PRO_002"
          req.instrução: "Em Fase: F1 - Código: C-01 - Objeto: Projeto - Requisito: Identificador CIPI"
          req.pset: "CPset_DadosProjeto"
          req.propriedade.nome: "CIPI"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Regex [0-9]+"

    - Indivíduo:
        nome: RQ_PRO_003
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-01 - Objeto: Projeto - Requisito: Identificador CIPI"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_003"
          ids.nome: "BIM_BR - RQ_PRO_003"
          req.instrução: "Em Fase: F2 - Código: C-01 - Objeto: Projeto - Requisito: Identificador CIPI"
          req.pset: "CPset_DadosProjeto"
          req.propriedade.nome: "CIPI"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Regex [0-9]+"

    - Indivíduo:
        nome: RQ_PRO_004
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-01 - Objeto: Projeto - Requisito: Identificador CIPI"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_004"
          ids.nome: "BIM_BR - RQ_PRO_004"
          req.instrução: "Em Fase: F3 - Código: C-01 - Objeto: Projeto - Requisito: Identificador CIPI"
          req.pset: "CPset_DadosProjeto"
          req.propriedade.nome: "CIPI"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Regex [0-9]+"

    - Indivíduo:
        nome: RQ_PRO_005
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-01 - Objeto: Projeto - Requisito: Identificador CIPI"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_005"
          ids.nome: "BIM_BR - RQ_PRO_005"
          req.instrução: "Em Fase: F4 - Código: C-01 - Objeto: Projeto - Requisito: Identificador CIPI"
          req.pset: "CPset_DadosProjeto"
          req.propriedade.nome: "CIPI"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Regex [0-9]+"

    - Indivíduo:
        nome: RQ_PRO_006
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-01 - Objeto: Projeto - Requisito: Identificador CIPI"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_006"
          ids.nome: "BIM_BR - RQ_PRO_006"
          req.instrução: "Em Fase: F5 - Código: C-01 - Objeto: Projeto - Requisito: Identificador CIPI"
          req.pset: "CPset_DadosProjeto"
          req.propriedade.nome: "CIPI"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Regex [0-9]+"

    - Indivíduo:
        nome: RQ_PRO_007
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-01 - Objeto: Projeto - Requisito: Identificador CIPI"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_007"
          ids.nome: "BIM_BR - RQ_PRO_007"
          req.instrução: "Em Fase: F6 - Código: C-01 - Objeto: Projeto - Requisito: Identificador CIPI"
          req.pset: "CPset_DadosProjeto"
          req.propriedade.nome: "CIPI"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Regex [0-9]+"

    - Indivíduo:
        nome: RQ_PRO_008
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-01 - Objeto: Projeto - Requisito: Identificador CIPI"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_008"
          ids.nome: "BIM_BR - RQ_PRO_008"
          req.instrução: "Em Fase: F7 - Código: C-01 - Objeto: Projeto - Requisito: Identificador CIPI"
          req.pset: "CPset_DadosProjeto"
          req.propriedade.nome: "CIPI"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "Regex [0-9]+"

    - Indivíduo:
        nome: RQ_PRO_009
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: C-01 - Objeto: Projeto - Requisito: IfcActor — Partes requerente e fornecedora líder (CNPJ); gestor, fiscal e responsável técnico quando designados (registro prof.)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCACTOR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_009"
          ids.nome: "BIM_BR - RQ_PRO_009"
          req.instrução: "Em Fase: F0 - Código: C-01 - Objeto: Projeto - Requisito: IfcActor — Partes requerente e fornecedora líder (CNPJ); gestor, fiscal e responsável técnico quando designados (registro prof.)"
          req.pset: "CPset_DadosEmpresa"
          req.propriedade.nome: "[ Empresa : CNPJ : Gestor : RegistroProfissional ]"
          req.propriedade.tipo: "[ IFCLABEL : IFCIDENTIFIER : IFCLABEL : IFCIDENTIFIER ]"
          req.propriedade.valor: "[ lider-nome : Regex [A-Z0-9]{12}[0-9]{2}|[A-Z0-9]{2}\.[A-Z0-9]{3}\.[A-Z0-9]{3}/[A-Z0-9]{4}-[0-9]{2} : gestor-nome : Regex (CREA|CAU)-[A-Z]{2}-[A-Z0-9]{5,12} ]"

    - Indivíduo:
        nome: RQ_PRO_010
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F1 - Código: C-01 - Objeto: Projeto - Requisito: IfcActor — Partes requerente e fornecedora líder (CNPJ); gestor, fiscal e responsável técnico quando designados (registro prof.)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCACTOR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_010"
          ids.nome: "BIM_BR - RQ_PRO_010"
          req.instrução: "Em Fase: F1 - Código: C-01 - Objeto: Projeto - Requisito: IfcActor — Partes requerente e fornecedora líder (CNPJ); gestor, fiscal e responsável técnico quando designados (registro prof.)"
          req.pset: "CPset_DadosEmpresa"
          req.propriedade.nome: "[ Empresa : CNPJ : Gestor : RegistroProfissional ]"
          req.propriedade.tipo: "[ IFCLABEL : IFCIDENTIFIER : IFCLABEL : IFCIDENTIFIER ]"
          req.propriedade.valor: "[ lider-nome : Regex [A-Z0-9]{12}[0-9]{2}|[A-Z0-9]{2}\.[A-Z0-9]{3}\.[A-Z0-9]{3}/[A-Z0-9]{4}-[0-9]{2} : gestor-nome : Regex (CREA|CAU)-[A-Z]{2}-[A-Z0-9]{5,12} ]"

    - Indivíduo:
        nome: RQ_PRO_011
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-01 - Objeto: Projeto - Requisito: IfcActor — Partes requerente e fornecedora líder (CNPJ); gestor, fiscal e responsável técnico quando designados (registro prof.)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCACTOR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_011"
          ids.nome: "BIM_BR - RQ_PRO_011"
          req.instrução: "Em Fase: F2 - Código: C-01 - Objeto: Projeto - Requisito: IfcActor — Partes requerente e fornecedora líder (CNPJ); gestor, fiscal e responsável técnico quando designados (registro prof.)"
          req.pset: "CPset_DadosEmpresa"
          req.propriedade.nome: "[ Empresa : CNPJ : Gestor : RegistroProfissional ]"
          req.propriedade.tipo: "[ IFCLABEL : IFCIDENTIFIER : IFCLABEL : IFCIDENTIFIER ]"
          req.propriedade.valor: "[ lider-nome : Regex [A-Z0-9]{12}[0-9]{2}|[A-Z0-9]{2}\.[A-Z0-9]{3}\.[A-Z0-9]{3}/[A-Z0-9]{4}-[0-9]{2} : gestor-nome : Regex (CREA|CAU)-[A-Z]{2}-[A-Z0-9]{5,12} ]"

    - Indivíduo:
        nome: RQ_PRO_012
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-01 - Objeto: Projeto - Requisito: IfcActor — Partes requerente e fornecedora líder (CNPJ); gestor, fiscal e responsável técnico quando designados (registro prof.)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCACTOR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_012"
          ids.nome: "BIM_BR - RQ_PRO_012"
          req.instrução: "Em Fase: F3 - Código: C-01 - Objeto: Projeto - Requisito: IfcActor — Partes requerente e fornecedora líder (CNPJ); gestor, fiscal e responsável técnico quando designados (registro prof.)"
          req.pset: "CPset_DadosEmpresa"
          req.propriedade.nome: "[ Empresa : CNPJ : Gestor : RegistroProfissional ]"
          req.propriedade.tipo: "[ IFCLABEL : IFCIDENTIFIER : IFCLABEL : IFCIDENTIFIER ]"
          req.propriedade.valor: "[ lider-nome : Regex [A-Z0-9]{12}[0-9]{2}|[A-Z0-9]{2}\.[A-Z0-9]{3}\.[A-Z0-9]{3}/[A-Z0-9]{4}-[0-9]{2} : gestor-nome : Regex (CREA|CAU)-[A-Z]{2}-[A-Z0-9]{5,12} ]"

    - Indivíduo:
        nome: RQ_PRO_013
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-01 - Objeto: Projeto - Requisito: IfcActor — Partes requerente e fornecedora líder (CNPJ); gestor, fiscal e responsável técnico quando designados (registro prof.)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCACTOR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_013"
          ids.nome: "BIM_BR - RQ_PRO_013"
          req.instrução: "Em Fase: F4 - Código: C-01 - Objeto: Projeto - Requisito: IfcActor — Partes requerente e fornecedora líder (CNPJ); gestor, fiscal e responsável técnico quando designados (registro prof.)"
          req.pset: "CPset_DadosEmpresa"
          req.propriedade.nome: "[ Empresa : CNPJ : Gestor : RegistroProfissional ]"
          req.propriedade.tipo: "[ IFCLABEL : IFCIDENTIFIER : IFCLABEL : IFCIDENTIFIER ]"
          req.propriedade.valor: "[ lider-nome : Regex [A-Z0-9]{12}[0-9]{2}|[A-Z0-9]{2}\.[A-Z0-9]{3}\.[A-Z0-9]{3}/[A-Z0-9]{4}-[0-9]{2} : gestor-nome : Regex (CREA|CAU)-[A-Z]{2}-[A-Z0-9]{5,12} ]"

    - Indivíduo:
        nome: RQ_PRO_014
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-01 - Objeto: Projeto - Requisito: IfcActor — Partes requerente e fornecedora líder (CNPJ); gestor, fiscal e responsável técnico quando designados (registro prof.)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCACTOR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_014"
          ids.nome: "BIM_BR - RQ_PRO_014"
          req.instrução: "Em Fase: F5 - Código: C-01 - Objeto: Projeto - Requisito: IfcActor — Partes requerente e fornecedora líder (CNPJ); gestor, fiscal e responsável técnico quando designados (registro prof.)"
          req.pset: "CPset_DadosEmpresa"
          req.propriedade.nome: "[ Empresa : CNPJ : Gestor : RegistroProfissional ]"
          req.propriedade.tipo: "[ IFCLABEL : IFCIDENTIFIER : IFCLABEL : IFCIDENTIFIER ]"
          req.propriedade.valor: "[ lider-nome : Regex [A-Z0-9]{12}[0-9]{2}|[A-Z0-9]{2}\.[A-Z0-9]{3}\.[A-Z0-9]{3}/[A-Z0-9]{4}-[0-9]{2} : gestor-nome : Regex (CREA|CAU)-[A-Z]{2}-[A-Z0-9]{5,12} ]"

    - Indivíduo:
        nome: RQ_PRO_015
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-01 - Objeto: Projeto - Requisito: IfcActor — Partes requerente e fornecedora líder (CNPJ); gestor, fiscal e responsável técnico quando designados (registro prof.)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCACTOR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_015"
          ids.nome: "BIM_BR - RQ_PRO_015"
          req.instrução: "Em Fase: F6 - Código: C-01 - Objeto: Projeto - Requisito: IfcActor — Partes requerente e fornecedora líder (CNPJ); gestor, fiscal e responsável técnico quando designados (registro prof.)"
          req.pset: "CPset_DadosEmpresa"
          req.propriedade.nome: "[ Empresa : CNPJ : Gestor : RegistroProfissional ]"
          req.propriedade.tipo: "[ IFCLABEL : IFCIDENTIFIER : IFCLABEL : IFCIDENTIFIER ]"
          req.propriedade.valor: "[ lider-nome : Regex [A-Z0-9]{12}[0-9]{2}|[A-Z0-9]{2}\.[A-Z0-9]{3}\.[A-Z0-9]{3}/[A-Z0-9]{4}-[0-9]{2} : gestor-nome : Regex (CREA|CAU)-[A-Z]{2}-[A-Z0-9]{5,12} ]"

    - Indivíduo:
        nome: RQ_PRO_016
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-01 - Objeto: Projeto - Requisito: IfcActor — Partes requerente e fornecedora líder (CNPJ); gestor, fiscal e responsável técnico quando designados (registro prof.)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCACTOR"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_016"
          ids.nome: "BIM_BR - RQ_PRO_016"
          req.instrução: "Em Fase: F7 - Código: C-01 - Objeto: Projeto - Requisito: IfcActor — Partes requerente e fornecedora líder (CNPJ); gestor, fiscal e responsável técnico quando designados (registro prof.)"
          req.pset: "CPset_DadosEmpresa"
          req.propriedade.nome: "[ Empresa : CNPJ : Gestor : RegistroProfissional ]"
          req.propriedade.tipo: "[ IFCLABEL : IFCIDENTIFIER : IFCLABEL : IFCIDENTIFIER ]"
          req.propriedade.valor: "[ lider-nome : Regex [A-Z0-9]{12}[0-9]{2}|[A-Z0-9]{2}\.[A-Z0-9]{3}\.[A-Z0-9]{3}/[A-Z0-9]{4}-[0-9]{2} : gestor-nome : Regex (CREA|CAU)-[A-Z]{2}-[A-Z0-9]{5,12} ]"

    - Indivíduo:
        nome: RQ_PRO_018
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: C-01 - Objeto: Projeto - Requisito: LongName — nome do empreendimento"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "LongName"
          req.atributo.valor: "-"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_018"
          ids.nome: "BIM_BR - RQ_PRO_018"
          req.instrução: "Em Fase: F0 - Código: C-01 - Objeto: Projeto - Requisito: LongName — nome do empreendimento"

    - Indivíduo:
        nome: RQ_PRO_021
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F1 - Código: C-01 - Objeto: Projeto - Requisito: LongName — nome do empreendimento"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "LongName"
          req.atributo.valor: "-"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_021"
          ids.nome: "BIM_BR - RQ_PRO_021"
          req.instrução: "Em Fase: F1 - Código: C-01 - Objeto: Projeto - Requisito: LongName — nome do empreendimento"

    - Indivíduo:
        nome: RQ_PRO_024
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-01 - Objeto: Projeto - Requisito: LongName — nome do empreendimento"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "LongName"
          req.atributo.valor: "-"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_024"
          ids.nome: "BIM_BR - RQ_PRO_024"
          req.instrução: "Em Fase: F2 - Código: C-01 - Objeto: Projeto - Requisito: LongName — nome do empreendimento"

    - Indivíduo:
        nome: RQ_PRO_027
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-01 - Objeto: Projeto - Requisito: LongName — nome do empreendimento"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "LongName"
          req.atributo.valor: "-"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_027"
          ids.nome: "BIM_BR - RQ_PRO_027"
          req.instrução: "Em Fase: F3 - Código: C-01 - Objeto: Projeto - Requisito: LongName — nome do empreendimento"

    - Indivíduo:
        nome: RQ_PRO_030
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-01 - Objeto: Projeto - Requisito: LongName — nome do empreendimento"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "LongName"
          req.atributo.valor: "-"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_030"
          ids.nome: "BIM_BR - RQ_PRO_030"
          req.instrução: "Em Fase: F4 - Código: C-01 - Objeto: Projeto - Requisito: LongName — nome do empreendimento"

    - Indivíduo:
        nome: RQ_PRO_033
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-01 - Objeto: Projeto - Requisito: LongName — nome do empreendimento"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "LongName"
          req.atributo.valor: "-"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_033"
          ids.nome: "BIM_BR - RQ_PRO_033"
          req.instrução: "Em Fase: F5 - Código: C-01 - Objeto: Projeto - Requisito: LongName — nome do empreendimento"

    - Indivíduo:
        nome: RQ_PRO_036
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-01 - Objeto: Projeto - Requisito: LongName — nome do empreendimento"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "LongName"
          req.atributo.valor: "-"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_036"
          ids.nome: "BIM_BR - RQ_PRO_036"
          req.instrução: "Em Fase: F6 - Código: C-01 - Objeto: Projeto - Requisito: LongName — nome do empreendimento"

    - Indivíduo:
        nome: RQ_PRO_039
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-01 - Objeto: Projeto - Requisito: LongName — nome do empreendimento"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "LongName"
          req.atributo.valor: "-"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_039"
          ids.nome: "BIM_BR - RQ_PRO_039"
          req.instrução: "Em Fase: F7 - Código: C-01 - Objeto: Projeto - Requisito: LongName — nome do empreendimento"

    - Indivíduo:
        nome: RQ_PRO_017
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: C-01 - Objeto: Projeto - Requisito: Name — Código do empreendimento definido por Regex e associado à Fase"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Name"
          req.atributo.valor: "Regex PRJ-PLA-[A-Z]{2}-[A-Z0-9]{5,12}"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_017"
          ids.nome: "BIM_BR - RQ_PRO_017"
          req.instrução: "Em Fase: F0 - Código: C-01 - Objeto: Projeto - Requisito: Name — Código do empreendimento definido por Regex e associado à Fase"

    - Indivíduo:
        nome: RQ_PRO_020
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F1 - Código: C-01 - Objeto: Projeto - Requisito: Name — Código do empreendimento definido por Regex e associado à Fase"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Name"
          req.atributo.valor: "Regex PRJ-EPR-[A-Z]{2}-[A-Z0-9]{5,12}"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_020"
          ids.nome: "BIM_BR - RQ_PRO_020"
          req.instrução: "Em Fase: F1 - Código: C-01 - Objeto: Projeto - Requisito: Name — Código do empreendimento definido por Regex e associado à Fase"

    - Indivíduo:
        nome: RQ_PRO_023
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-01 - Objeto: Projeto - Requisito: Name — Código do empreendimento definido por Regex e associado à Fase"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Name"
          req.atributo.valor: "Regex PRJ-ANT-[A-Z]{2}-[A-Z0-9]{5,12}"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_023"
          ids.nome: "BIM_BR - RQ_PRO_023"
          req.instrução: "Em Fase: F2 - Código: C-01 - Objeto: Projeto - Requisito: Name — Código do empreendimento definido por Regex e associado à Fase"

    - Indivíduo:
        nome: RQ_PRO_026
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-01 - Objeto: Projeto - Requisito: Name — Código do empreendimento definido por Regex e associado à Fase"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Name"
          req.atributo.valor: "Regex PRJ-BAS-[A-Z]{2}-[A-Z0-9]{5,12}"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_026"
          ids.nome: "BIM_BR - RQ_PRO_026"
          req.instrução: "Em Fase: F3 - Código: C-01 - Objeto: Projeto - Requisito: Name — Código do empreendimento definido por Regex e associado à Fase"

    - Indivíduo:
        nome: RQ_PRO_029
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-01 - Objeto: Projeto - Requisito: Name — Código do empreendimento definido por Regex e associado à Fase"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Name"
          req.atributo.valor: "Regex PRJ-PXE-[A-Z]{2}-[A-Z0-9]{5,12}"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_029"
          ids.nome: "BIM_BR - RQ_PRO_029"
          req.instrução: "Em Fase: F4 - Código: C-01 - Objeto: Projeto - Requisito: Name — Código do empreendimento definido por Regex e associado à Fase"

    - Indivíduo:
        nome: RQ_PRO_032
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-01 - Objeto: Projeto - Requisito: Name — Código do empreendimento definido por Regex e associado à Fase"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Name"
          req.atributo.valor: "Regex PRJ-EXE-[A-Z]{2}-[A-Z0-9]{5,12}"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_032"
          ids.nome: "BIM_BR - RQ_PRO_032"
          req.instrução: "Em Fase: F5 - Código: C-01 - Objeto: Projeto - Requisito: Name — Código do empreendimento definido por Regex e associado à Fase"

    - Indivíduo:
        nome: RQ_PRO_035
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-01 - Objeto: Projeto - Requisito: Name — Código do empreendimento definido por Regex e associado à Fase"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Name"
          req.atributo.valor: "Regex PRJ-ABU-[A-Z]{2}-[A-Z0-9]{5,12}"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_035"
          ids.nome: "BIM_BR - RQ_PRO_035"
          req.instrução: "Em Fase: F6 - Código: C-01 - Objeto: Projeto - Requisito: Name — Código do empreendimento definido por Regex e associado à Fase"

    - Indivíduo:
        nome: RQ_PRO_038
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-01 - Objeto: Projeto - Requisito: Name — Código do empreendimento definido por Regex e associado à Fase"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Name"
          req.atributo.valor: "Regex PRJ-OPE-[A-Z]{2}-[A-Z0-9]{5,12}"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_038"
          ids.nome: "BIM_BR - RQ_PRO_038"
          req.instrução: "Em Fase: F7 - Código: C-01 - Objeto: Projeto - Requisito: Name — Código do empreendimento definido por Regex e associado à Fase"

    - Indivíduo:
        nome: RQ_PRO_019
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: C-01 - Objeto: Projeto - Requisito: Phase — Fase F0 da ficha"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Phase"
          req.atributo.valor: "Fase F0"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_019"
          ids.nome: "BIM_BR - RQ_PRO_019"
          req.instrução: "Em Fase: F0 - Código: C-01 - Objeto: Projeto - Requisito: Phase — Fase F0 da ficha"

    - Indivíduo:
        nome: RQ_PRO_022
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F1 - Código: C-01 - Objeto: Projeto - Requisito: Phase — Fase F1 da ficha"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Phase"
          req.atributo.valor: "Fase F1"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_022"
          ids.nome: "BIM_BR - RQ_PRO_022"
          req.instrução: "Em Fase: F1 - Código: C-01 - Objeto: Projeto - Requisito: Phase — Fase F1 da ficha"

    - Indivíduo:
        nome: RQ_PRO_025
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-01 - Objeto: Projeto - Requisito: Phase — Fase F2 da ficha"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Phase"
          req.atributo.valor: "Fase F2"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_025"
          ids.nome: "BIM_BR - RQ_PRO_025"
          req.instrução: "Em Fase: F2 - Código: C-01 - Objeto: Projeto - Requisito: Phase — Fase F2 da ficha"

    - Indivíduo:
        nome: RQ_PRO_028
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-01 - Objeto: Projeto - Requisito: Phase — Fase F3 da ficha"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Phase"
          req.atributo.valor: "Fase F3"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_028"
          ids.nome: "BIM_BR - RQ_PRO_028"
          req.instrução: "Em Fase: F3 - Código: C-01 - Objeto: Projeto - Requisito: Phase — Fase F3 da ficha"

    - Indivíduo:
        nome: RQ_PRO_031
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-01 - Objeto: Projeto - Requisito: Phase — Fase F4 da ficha"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Phase"
          req.atributo.valor: "Fase F4"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_031"
          ids.nome: "BIM_BR - RQ_PRO_031"
          req.instrução: "Em Fase: F4 - Código: C-01 - Objeto: Projeto - Requisito: Phase — Fase F4 da ficha"

    - Indivíduo:
        nome: RQ_PRO_034
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-01 - Objeto: Projeto - Requisito: Phase — Fase F5 da ficha"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Phase"
          req.atributo.valor: "Fase F5"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_034"
          ids.nome: "BIM_BR - RQ_PRO_034"
          req.instrução: "Em Fase: F5 - Código: C-01 - Objeto: Projeto - Requisito: Phase — Fase F5 da ficha"

    - Indivíduo:
        nome: RQ_PRO_037
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-01 - Objeto: Projeto - Requisito: Phase — Fase F6 da ficha"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Phase"
          req.atributo.valor: "Fase F6"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_037"
          ids.nome: "BIM_BR - RQ_PRO_037"
          req.instrução: "Em Fase: F6 - Código: C-01 - Objeto: Projeto - Requisito: Phase — Fase F6 da ficha"

    - Indivíduo:
        nome: RQ_PRO_040
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-01 - Objeto: Projeto - Requisito: Phase — Fase F7 da ficha"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Phase"
          req.atributo.valor: "Fase F7"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_040"
          ids.nome: "BIM_BR - RQ_PRO_040"
          req.instrução: "Em Fase: F7 - Código: C-01 - Objeto: Projeto - Requisito: Phase — Fase F7 da ficha"

    - Indivíduo:
        nome: RQ_PRO_041
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: C-01 - Objeto: Projeto - Requisito: IfcDocumentInformation — Instrumento contratual (tipo e número) e ART/RRT (número)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOCUMENTINFORMATION"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "[ Identification : Name : Location : Revision ]"
          req.atributo.valor: "[ Identifica : Nome : Locar : Revisão ]"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_041"
          ids.nome: "BIM_BR - RQ_PRO_041"
          req.instrução: "Em Fase: F0 - Código: C-01 - Objeto: Projeto - Requisito: IfcDocumentInformation — Instrumento contratual (tipo e número) e ART/RRT (número)"
          req.pset: "CPset_DadosEmpresa"
          req.propriedade.nome: "[ Contrato-Tipo : Contrato-Num : ART : RRT ]"
          req.propriedade.tipo: "[ IFCLABEL : IFCIDENTIFIER : IFCIDENTIFIER : IFCIDENTIFIER ]"
          req.propriedade.valor: "[ TipodeContrato : Regex (Contrato)-[A-Z]{2}-[A-Z0-9]{5,12} : Regex (ART)-[A-Z]{2}-[A-Z0-9]{5,12} : Regex (RRT)-[A-Z]{2}-[A-Z0-9]{5,12} ]"

    - Indivíduo:
        nome: RQ_PRO_042
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F1 - Código: C-01 - Objeto: Projeto - Requisito: IfcDocumentInformation — Instrumento contratual (tipo e número) e ART/RRT (número)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOCUMENTINFORMATION"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "[ Identification : Name : Location : Revision ]"
          req.atributo.valor: "[ Identifica : Nome : Locar : Revisão ]"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_042"
          ids.nome: "BIM_BR - RQ_PRO_042"
          req.instrução: "Em Fase: F1 - Código: C-01 - Objeto: Projeto - Requisito: IfcDocumentInformation — Instrumento contratual (tipo e número) e ART/RRT (número)"
          req.pset: "CPset_DadosEmpresa"
          req.propriedade.nome: "[ Contrato-Tipo : Contrato-Num : ART : RRT ]"
          req.propriedade.tipo: "[ IFCLABEL : IFCIDENTIFIER : IFCIDENTIFIER : IFCIDENTIFIER ]"
          req.propriedade.valor: "[ TipodeContrato : Regex (Contrato)-[A-Z]{2}-[A-Z0-9]{5,12} : Regex (ART)-[A-Z]{2}-[A-Z0-9]{5,12} : Regex (RRT)-[A-Z]{2}-[A-Z0-9]{5,12} ]"

    - Indivíduo:
        nome: RQ_PRO_043
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-01 - Objeto: Projeto - Requisito: IfcDocumentInformation — Instrumento contratual (tipo e número) e ART/RRT (número)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOCUMENTINFORMATION"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "[ Identification : Name : Location : Revision ]"
          req.atributo.valor: "[ Identifica : Nome : Locar : Revisão ]"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_043"
          ids.nome: "BIM_BR - RQ_PRO_043"
          req.instrução: "Em Fase: F2 - Código: C-01 - Objeto: Projeto - Requisito: IfcDocumentInformation — Instrumento contratual (tipo e número) e ART/RRT (número)"
          req.pset: "CPset_DadosEmpresa"
          req.propriedade.nome: "[ Contrato-Tipo : Contrato-Num : ART : RRT ]"
          req.propriedade.tipo: "[ IFCLABEL : IFCIDENTIFIER : IFCIDENTIFIER : IFCIDENTIFIER ]"
          req.propriedade.valor: "[ TipodeContrato : Regex (Contrato)-[A-Z]{2}-[A-Z0-9]{5,12} : Regex (ART)-[A-Z]{2}-[A-Z0-9]{5,12} : Regex (RRT)-[A-Z]{2}-[A-Z0-9]{5,12} ]"

    - Indivíduo:
        nome: RQ_PRO_044
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-01 - Objeto: Projeto - Requisito: IfcDocumentInformation — Instrumento contratual (tipo e número) e ART/RRT (número)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOCUMENTINFORMATION"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "[ Identification : Name : Location : Revision ]"
          req.atributo.valor: "[ Identifica : Nome : Locar : Revisão ]"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_044"
          ids.nome: "BIM_BR - RQ_PRO_044"
          req.instrução: "Em Fase: F3 - Código: C-01 - Objeto: Projeto - Requisito: IfcDocumentInformation — Instrumento contratual (tipo e número) e ART/RRT (número)"
          req.pset: "CPset_DadosEmpresa"
          req.propriedade.nome: "[ Contrato-Tipo : Contrato-Num : ART : RRT ]"
          req.propriedade.tipo: "[ IFCLABEL : IFCIDENTIFIER : IFCIDENTIFIER : IFCIDENTIFIER ]"
          req.propriedade.valor: "[ TipodeContrato : Regex (Contrato)-[A-Z]{2}-[A-Z0-9]{5,12} : Regex (ART)-[A-Z]{2}-[A-Z0-9]{5,12} : Regex (RRT)-[A-Z]{2}-[A-Z0-9]{5,12} ]"

    - Indivíduo:
        nome: RQ_PRO_045
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-01 - Objeto: Projeto - Requisito: IfcDocumentInformation — Instrumento contratual (tipo e número) e ART/RRT (número)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOCUMENTINFORMATION"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "[ Identification : Name : Location : Revision ]"
          req.atributo.valor: "[ Identifica : Nome : Locar : Revisão ]"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_045"
          ids.nome: "BIM_BR - RQ_PRO_045"
          req.instrução: "Em Fase: F4 - Código: C-01 - Objeto: Projeto - Requisito: IfcDocumentInformation — Instrumento contratual (tipo e número) e ART/RRT (número)"
          req.pset: "CPset_DadosEmpresa"
          req.propriedade.nome: "[ Contrato-Tipo : Contrato-Num : ART : RRT ]"
          req.propriedade.tipo: "[ IFCLABEL : IFCIDENTIFIER : IFCIDENTIFIER : IFCIDENTIFIER ]"
          req.propriedade.valor: "[ TipodeContrato : Regex (Contrato)-[A-Z]{2}-[A-Z0-9]{5,12} : Regex (ART)-[A-Z]{2}-[A-Z0-9]{5,12} : Regex (RRT)-[A-Z]{2}-[A-Z0-9]{5,12} ]"

    - Indivíduo:
        nome: RQ_PRO_046
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-01 - Objeto: Projeto - Requisito: IfcDocumentInformation — Instrumento contratual (tipo e número) e ART/RRT (número)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOCUMENTINFORMATION"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "[ Identification : Name : Location : Revision ]"
          req.atributo.valor: "[ Identifica : Nome : Locar : Revisão ]"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_046"
          ids.nome: "BIM_BR - RQ_PRO_046"
          req.instrução: "Em Fase: F5 - Código: C-01 - Objeto: Projeto - Requisito: IfcDocumentInformation — Instrumento contratual (tipo e número) e ART/RRT (número)"
          req.pset: "CPset_DadosEmpresa"
          req.propriedade.nome: "[ Contrato-Tipo : Contrato-Num : ART : RRT ]"
          req.propriedade.tipo: "[ IFCLABEL : IFCIDENTIFIER : IFCIDENTIFIER : IFCIDENTIFIER ]"
          req.propriedade.valor: "[ TipodeContrato : Regex (Contrato)-[A-Z]{2}-[A-Z0-9]{5,12} : Regex (ART)-[A-Z]{2}-[A-Z0-9]{5,12} : Regex (RRT)-[A-Z]{2}-[A-Z0-9]{5,12} ]"

    - Indivíduo:
        nome: RQ_PRO_047
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-01 - Objeto: Projeto - Requisito: IfcDocumentInformation — Instrumento contratual (tipo e número) e ART/RRT (número)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOCUMENTINFORMATION"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "[ Identification : Name : Location : Revision ]"
          req.atributo.valor: "[ Identifica : Nome : Locar : Revisão ]"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_047"
          ids.nome: "BIM_BR - RQ_PRO_047"
          req.instrução: "Em Fase: F6 - Código: C-01 - Objeto: Projeto - Requisito: IfcDocumentInformation — Instrumento contratual (tipo e número) e ART/RRT (número)"
          req.pset: "CPset_DadosEmpresa"
          req.propriedade.nome: "[ Contrato-Tipo : Contrato-Num : ART : RRT ]"
          req.propriedade.tipo: "[ IFCLABEL : IFCIDENTIFIER : IFCIDENTIFIER : IFCIDENTIFIER ]"
          req.propriedade.valor: "[ TipodeContrato : Regex (Contrato)-[A-Z]{2}-[A-Z0-9]{5,12} : Regex (ART)-[A-Z]{2}-[A-Z0-9]{5,12} : Regex (RRT)-[A-Z]{2}-[A-Z0-9]{5,12} ]"

    - Indivíduo:
        nome: RQ_PRO_048
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-01 - Objeto: Projeto - Requisito: IfcDocumentInformation — Instrumento contratual (tipo e número) e ART/RRT (número)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCDOCUMENTINFORMATION"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "[ Identification : Name : Location : Revision ]"
          req.atributo.valor: "[ Identifica : Nome : Locar : Revisão ]"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_048"
          ids.nome: "BIM_BR - RQ_PRO_048"
          req.instrução: "Em Fase: F7 - Código: C-01 - Objeto: Projeto - Requisito: IfcDocumentInformation — Instrumento contratual (tipo e número) e ART/RRT (número)"
          req.pset: "CPset_DadosEmpresa"
          req.propriedade.nome: "[ Contrato-Tipo : Contrato-Num : ART : RRT ]"
          req.propriedade.tipo: "[ IFCLABEL : IFCIDENTIFIER : IFCIDENTIFIER : IFCIDENTIFIER ]"
          req.propriedade.valor: "[ TipodeContrato : Regex (Contrato)-[A-Z]{2}-[A-Z0-9]{5,12} : Regex (ART)-[A-Z]{2}-[A-Z0-9]{5,12} : Regex (RRT)-[A-Z]{2}-[A-Z0-9]{5,12} ]"

    - Indivíduo:
        nome: RQ_PRO_049
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: C-01 - Objeto: Projeto - Requisito: Pset_ProjectCommon.ProjectType — tipo de intervenção (só no IFC4X3_ADD2)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_049"
          ids.nome: "BIM_BR - RQ_PRO_049"
          req.instrução: "Em Fase: F0 - Código: C-01 - Objeto: Projeto - Requisito: Pset_ProjectCommon.ProjectType — tipo de intervenção (só no IFC4X3_ADD2)"
          req.pset: "Pset_ProjectCommon"
          req.propriedade.nome: "ProjectType"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ MODIFICATION :  NEWBUILD : OPERATIONMAINTENANCE : RENOVATION : REPAIR ]"

    - Indivíduo:
        nome: RQ_PRO_050
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F1 - Código: C-01 - Objeto: Projeto - Requisito: Pset_ProjectCommon.ProjectType — tipo de intervenção (só no IFC4X3_ADD2)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_050"
          ids.nome: "BIM_BR - RQ_PRO_050"
          req.instrução: "Em Fase: F1 - Código: C-01 - Objeto: Projeto - Requisito: Pset_ProjectCommon.ProjectType — tipo de intervenção (só no IFC4X3_ADD2)"
          req.pset: "Pset_ProjectCommon"
          req.propriedade.nome: "ProjectType"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ MODIFICATION :  NEWBUILD : OPERATIONMAINTENANCE : RENOVATION : REPAIR ]"

    - Indivíduo:
        nome: RQ_PRO_051
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-01 - Objeto: Projeto - Requisito: Pset_ProjectCommon.ProjectType — tipo de intervenção (só no IFC4X3_ADD2)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_051"
          ids.nome: "BIM_BR - RQ_PRO_051"
          req.instrução: "Em Fase: F2 - Código: C-01 - Objeto: Projeto - Requisito: Pset_ProjectCommon.ProjectType — tipo de intervenção (só no IFC4X3_ADD2)"
          req.pset: "Pset_ProjectCommon"
          req.propriedade.nome: "ProjectType"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ MODIFICATION :  NEWBUILD : OPERATIONMAINTENANCE : RENOVATION : REPAIR ]"

    - Indivíduo:
        nome: RQ_PRO_052
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-01 - Objeto: Projeto - Requisito: Pset_ProjectCommon.ProjectType — tipo de intervenção (só no IFC4X3_ADD2)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_052"
          ids.nome: "BIM_BR - RQ_PRO_052"
          req.instrução: "Em Fase: F3 - Código: C-01 - Objeto: Projeto - Requisito: Pset_ProjectCommon.ProjectType — tipo de intervenção (só no IFC4X3_ADD2)"
          req.pset: "Pset_ProjectCommon"
          req.propriedade.nome: "ProjectType"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ MODIFICATION :  NEWBUILD : OPERATIONMAINTENANCE : RENOVATION : REPAIR ]"

    - Indivíduo:
        nome: RQ_PRO_053
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-01 - Objeto: Projeto - Requisito: Pset_ProjectCommon.ProjectType — tipo de intervenção (só no IFC4X3_ADD2)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_053"
          ids.nome: "BIM_BR - RQ_PRO_053"
          req.instrução: "Em Fase: F4 - Código: C-01 - Objeto: Projeto - Requisito: Pset_ProjectCommon.ProjectType — tipo de intervenção (só no IFC4X3_ADD2)"
          req.pset: "Pset_ProjectCommon"
          req.propriedade.nome: "ProjectType"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ MODIFICATION :  NEWBUILD : OPERATIONMAINTENANCE : RENOVATION : REPAIR ]"

    - Indivíduo:
        nome: RQ_PRO_054
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-01 - Objeto: Projeto - Requisito: Pset_ProjectCommon.ProjectType — tipo de intervenção (só no IFC4X3_ADD2)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_054"
          ids.nome: "BIM_BR - RQ_PRO_054"
          req.instrução: "Em Fase: F5 - Código: C-01 - Objeto: Projeto - Requisito: Pset_ProjectCommon.ProjectType — tipo de intervenção (só no IFC4X3_ADD2)"
          req.pset: "Pset_ProjectCommon"
          req.propriedade.nome: "ProjectType"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ MODIFICATION :  NEWBUILD : OPERATIONMAINTENANCE : RENOVATION : REPAIR ]"

    - Indivíduo:
        nome: RQ_PRO_055
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-01 - Objeto: Projeto - Requisito: Pset_ProjectCommon.ProjectType — tipo de intervenção (só no IFC4X3_ADD2)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_055"
          ids.nome: "BIM_BR - RQ_PRO_055"
          req.instrução: "Em Fase: F6 - Código: C-01 - Objeto: Projeto - Requisito: Pset_ProjectCommon.ProjectType — tipo de intervenção (só no IFC4X3_ADD2)"
          req.pset: "Pset_ProjectCommon"
          req.propriedade.nome: "ProjectType"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ MODIFICATION :  NEWBUILD : OPERATIONMAINTENANCE : RENOVATION : REPAIR ]"

    - Indivíduo:
        nome: RQ_PRO_056
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-01 - Objeto: Projeto - Requisito: Pset_ProjectCommon.ProjectType — tipo de intervenção (só no IFC4X3_ADD2)"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PRO_056"
          ids.nome: "BIM_BR - RQ_PRO_056"
          req.instrução: "Em Fase: F7 - Código: C-01 - Objeto: Projeto - Requisito: Pset_ProjectCommon.ProjectType — tipo de intervenção (só no IFC4X3_ADD2)"
          req.pset: "Pset_ProjectCommon"
          req.propriedade.nome: "ProjectType"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ MODIFICATION :  NEWBUILD : OPERATIONMAINTENANCE : RENOVATION : REPAIR ]"

    - Indivíduo:
        nome: RQ_PRO_057
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "LENGTHUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ METRE               : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_057"
          ids.nome: "BIM_BR - RQ_PRO_057"
          req.instrução: "Em Fase: F0 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros"

    - Indivíduo:
        nome: RQ_PRO_058
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F1 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "LENGTHUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ METRE               : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_058"
          ids.nome: "BIM_BR - RQ_PRO_058"
          req.instrução: "Em Fase: F1 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros"

    - Indivíduo:
        nome: RQ_PRO_059
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "LENGTHUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ METRE               : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_059"
          ids.nome: "BIM_BR - RQ_PRO_059"
          req.instrução: "Em Fase: F2 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros"

    - Indivíduo:
        nome: RQ_PRO_060
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "LENGTHUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ METRE               : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_060"
          ids.nome: "BIM_BR - RQ_PRO_060"
          req.instrução: "Em Fase: F3 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros"

    - Indivíduo:
        nome: RQ_PRO_061
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "LENGTHUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ METRE               : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_061"
          ids.nome: "BIM_BR - RQ_PRO_061"
          req.instrução: "Em Fase: F4 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros"

    - Indivíduo:
        nome: RQ_PRO_062
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "LENGTHUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ METRE               : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_062"
          ids.nome: "BIM_BR - RQ_PRO_062"
          req.instrução: "Em Fase: F5 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros"

    - Indivíduo:
        nome: RQ_PRO_063
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "LENGTHUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ METRE               : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_063"
          ids.nome: "BIM_BR - RQ_PRO_063"
          req.instrução: "Em Fase: F6 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros"

    - Indivíduo:
        nome: RQ_PRO_064
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "LENGTHUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ METRE               : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_064"
          ids.nome: "BIM_BR - RQ_PRO_064"
          req.instrução: "Em Fase: F7 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros"

    - Indivíduo:
        nome: RQ_PRO_065
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros quadrados"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "AREAUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ SQUARE_METRE : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_065"
          ids.nome: "BIM_BR - RQ_PRO_065"
          req.instrução: "Em Fase: F0 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros quadrados"

    - Indivíduo:
        nome: RQ_PRO_066
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F1 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros quadrados"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "AREAUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ SQUARE_METRE : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_066"
          ids.nome: "BIM_BR - RQ_PRO_066"
          req.instrução: "Em Fase: F1 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros quadrados"

    - Indivíduo:
        nome: RQ_PRO_067
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros quadrados"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "AREAUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ SQUARE_METRE : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_067"
          ids.nome: "BIM_BR - RQ_PRO_067"
          req.instrução: "Em Fase: F2 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros quadrados"

    - Indivíduo:
        nome: RQ_PRO_068
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros quadrados"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "AREAUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ SQUARE_METRE : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_068"
          ids.nome: "BIM_BR - RQ_PRO_068"
          req.instrução: "Em Fase: F3 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros quadrados"

    - Indivíduo:
        nome: RQ_PRO_069
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros quadrados"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "AREAUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ SQUARE_METRE : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_069"
          ids.nome: "BIM_BR - RQ_PRO_069"
          req.instrução: "Em Fase: F4 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros quadrados"

    - Indivíduo:
        nome: RQ_PRO_070
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros quadrados"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "AREAUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ SQUARE_METRE : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_070"
          ids.nome: "BIM_BR - RQ_PRO_070"
          req.instrução: "Em Fase: F5 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros quadrados"

    - Indivíduo:
        nome: RQ_PRO_071
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros quadrados"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "AREAUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ SQUARE_METRE : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_071"
          ids.nome: "BIM_BR - RQ_PRO_071"
          req.instrução: "Em Fase: F6 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros quadrados"

    - Indivíduo:
        nome: RQ_PRO_072
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros quadrados"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "AREAUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ SQUARE_METRE : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_072"
          ids.nome: "BIM_BR - RQ_PRO_072"
          req.instrução: "Em Fase: F7 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros quadrados"

    - Indivíduo:
        nome: RQ_PRO_073
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros cúbicos"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "VOLUMEUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ CUBIC_METRE    : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_073"
          ids.nome: "BIM_BR - RQ_PRO_073"
          req.instrução: "Em Fase: F0 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros cúbicos"

    - Indivíduo:
        nome: RQ_PRO_074
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F1 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros cúbicos"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "VOLUMEUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ CUBIC_METRE    : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_074"
          ids.nome: "BIM_BR - RQ_PRO_074"
          req.instrução: "Em Fase: F1 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros cúbicos"

    - Indivíduo:
        nome: RQ_PRO_075
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros cúbicos"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "VOLUMEUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ CUBIC_METRE    : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_075"
          ids.nome: "BIM_BR - RQ_PRO_075"
          req.instrução: "Em Fase: F2 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros cúbicos"

    - Indivíduo:
        nome: RQ_PRO_076
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros cúbicos"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "VOLUMEUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ CUBIC_METRE    : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_076"
          ids.nome: "BIM_BR - RQ_PRO_076"
          req.instrução: "Em Fase: F3 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros cúbicos"

    - Indivíduo:
        nome: RQ_PRO_077
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros cúbicos"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "VOLUMEUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ CUBIC_METRE    : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_077"
          ids.nome: "BIM_BR - RQ_PRO_077"
          req.instrução: "Em Fase: F4 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros cúbicos"

    - Indivíduo:
        nome: RQ_PRO_078
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros cúbicos"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "VOLUMEUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ CUBIC_METRE    : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_078"
          ids.nome: "BIM_BR - RQ_PRO_078"
          req.instrução: "Em Fase: F5 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros cúbicos"

    - Indivíduo:
        nome: RQ_PRO_079
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros cúbicos"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "VOLUMEUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ CUBIC_METRE    : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_079"
          ids.nome: "BIM_BR - RQ_PRO_079"
          req.instrução: "Em Fase: F6 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros cúbicos"

    - Indivíduo:
        nome: RQ_PRO_080
        classe: BR.A.Projeto
        Fatos:
          é.pertencente.a: "BR_Req_de_Projeto"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros cúbicos"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSIUNIT"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          ids.atributo.nome: "UnitType"
          ids.atributo.valor: "VOLUMEUNIT"
          req.atributo.nome: "[ Name : Prefix ]"
          req.atributo.valor: "[ CUBIC_METRE    : null ]"
          req.cardinalidade: "[ required : prohibited ]"
          ids.id: "BIM_BR - RQ_PRO_080"
          ids.nome: "BIM_BR - RQ_PRO_080"
          req.instrução: "Em Fase: F7 - Código: C-01 - Objeto: Projeto - Requisito: IfcUnitAssignment — SI metros cúbicos"

    - Indivíduo:
        nome: BR_Req_de_Terreno
        classe: BR.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação do Terreno. Em Fase de desenvolvimento."
          ids.entidade.classe: "IFCSITE"
          ids.id: "BIM_BR - BR_Req_de_Terreno"

    - Indivíduo:
        nome: RQ_TER_001
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F1 - Código: C-02 - Objeto: Terreno - Requisito: Name"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_001"
          ids.nome: "BIM_BR - RQ_TER_001"
          req.instrução: "Em Fase: F1 - Código: C-02 - Objeto: Terreno - Requisito: Name"

    - Indivíduo:
        nome: RQ_TER_002
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-02 - Objeto: Terreno - Requisito: Name"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_002"
          ids.nome: "BIM_BR - RQ_TER_002"
          req.instrução: "Em Fase: F2 - Código: C-02 - Objeto: Terreno - Requisito: Name"

    - Indivíduo:
        nome: RQ_TER_003
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-02 - Objeto: Terreno - Requisito: Name"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_003"
          ids.nome: "BIM_BR - RQ_TER_003"
          req.instrução: "Em Fase: F3 - Código: C-02 - Objeto: Terreno - Requisito: Name"

    - Indivíduo:
        nome: RQ_TER_004
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-02 - Objeto: Terreno - Requisito: Name"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_004"
          ids.nome: "BIM_BR - RQ_TER_004"
          req.instrução: "Em Fase: F4 - Código: C-02 - Objeto: Terreno - Requisito: Name"

    - Indivíduo:
        nome: RQ_TER_005
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-02 - Objeto: Terreno - Requisito: Name"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_005"
          ids.nome: "BIM_BR - RQ_TER_005"
          req.instrução: "Em Fase: F5 - Código: C-02 - Objeto: Terreno - Requisito: Name"

    - Indivíduo:
        nome: RQ_TER_006
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-02 - Objeto: Terreno - Requisito: Name"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_006"
          ids.nome: "BIM_BR - RQ_TER_006"
          req.instrução: "Em Fase: F6 - Código: C-02 - Objeto: Terreno - Requisito: Name"

    - Indivíduo:
        nome: RQ_TER_007
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-02 - Objeto: Terreno - Requisito: Name"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_007"
          ids.nome: "BIM_BR - RQ_TER_007"
          req.instrução: "Em Fase: F7 - Código: C-02 - Objeto: Terreno - Requisito: Name"

    - Indivíduo:
        nome: RQ_TER_008
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: C-02 - Objeto: Terreno - Requisito: Endereço do empreendimento (país, UF, município, CEP, logradouro) — no IFC4, SiteAddress (IfcPostalAddress); no IFC4X3_ADD2, Pset_Address"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_008"
          ids.nome: "BIM_BR - RQ_TER_008"
          req.instrução: "Em Fase: F0 - Código: C-02 - Objeto: Terreno - Requisito: Endereço do empreendimento (país, UF, município, CEP, logradouro) — no IFC4, SiteAddress (IfcPostalAddress); no IFC4X3_ADD2, Pset_Address"
          req.pset: "Pset_Address"
          req.propriedade.nome: "[ Country : Region : Town : PostalCode : AddressLines ]"
          req.dado.tipo: "[ IFCLABEL : IFCLABEL : IFCLABEL : IFCLABEL : IFCLABEL ]"
          req.propriedade.valor: "[ BR : RJ : Rio de Janeiro : 21941-909 : Athos da Silveira Ramos, 149 ]"

    - Indivíduo:
        nome: RQ_TER_009
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F1 - Código: C-02 - Objeto: Terreno - Requisito: Endereço do empreendimento (país, UF, município, CEP, logradouro) — no IFC4, SiteAddress (IfcPostalAddress); no IFC4X3_ADD2, Pset_Address"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_009"
          ids.nome: "BIM_BR - RQ_TER_009"
          req.instrução: "Em Fase: F1 - Código: C-02 - Objeto: Terreno - Requisito: Endereço do empreendimento (país, UF, município, CEP, logradouro) — no IFC4, SiteAddress (IfcPostalAddress); no IFC4X3_ADD2, Pset_Address"
          req.pset: "Pset_Address"
          req.propriedade.nome: "[ Country : Region : Town : PostalCode : AddressLines ]"
          req.dado.tipo: "[ IFCLABEL : IFCLABEL : IFCLABEL : IFCLABEL : IFCLABEL ]"
          req.propriedade.valor: "[ BR : RJ : Rio de Janeiro : 21941-909 : Athos da Silveira Ramos, 149 ]"

    - Indivíduo:
        nome: RQ_TER_010
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-02 - Objeto: Terreno - Requisito: Endereço do empreendimento (país, UF, município, CEP, logradouro) — no IFC4, SiteAddress (IfcPostalAddress); no IFC4X3_ADD2, Pset_Address"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_010"
          ids.nome: "BIM_BR - RQ_TER_010"
          req.instrução: "Em Fase: F2 - Código: C-02 - Objeto: Terreno - Requisito: Endereço do empreendimento (país, UF, município, CEP, logradouro) — no IFC4, SiteAddress (IfcPostalAddress); no IFC4X3_ADD2, Pset_Address"
          req.pset: "Pset_Address"
          req.propriedade.nome: "[ Country : Region : Town : PostalCode : AddressLines ]"
          req.dado.tipo: "[ IFCLABEL : IFCLABEL : IFCLABEL : IFCLABEL : IFCLABEL ]"
          req.propriedade.valor: "[ BR : RJ : Rio de Janeiro : 21941-909 : Athos da Silveira Ramos, 149 ]"

    - Indivíduo:
        nome: RQ_TER_011
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-02 - Objeto: Terreno - Requisito: Endereço do empreendimento (país, UF, município, CEP, logradouro) — no IFC4, SiteAddress (IfcPostalAddress); no IFC4X3_ADD2, Pset_Address"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_011"
          ids.nome: "BIM_BR - RQ_TER_011"
          req.instrução: "Em Fase: F3 - Código: C-02 - Objeto: Terreno - Requisito: Endereço do empreendimento (país, UF, município, CEP, logradouro) — no IFC4, SiteAddress (IfcPostalAddress); no IFC4X3_ADD2, Pset_Address"
          req.pset: "Pset_Address"
          req.propriedade.nome: "[ Country : Region : Town : PostalCode : AddressLines ]"
          req.dado.tipo: "[ IFCLABEL : IFCLABEL : IFCLABEL : IFCLABEL : IFCLABEL ]"
          req.propriedade.valor: "[ BR : RJ : Rio de Janeiro : 21941-909 : Athos da Silveira Ramos, 149 ]"

    - Indivíduo:
        nome: RQ_TER_012
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-02 - Objeto: Terreno - Requisito: Endereço do empreendimento (país, UF, município, CEP, logradouro) — no IFC4, SiteAddress (IfcPostalAddress); no IFC4X3_ADD2, Pset_Address"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_012"
          ids.nome: "BIM_BR - RQ_TER_012"
          req.instrução: "Em Fase: F4 - Código: C-02 - Objeto: Terreno - Requisito: Endereço do empreendimento (país, UF, município, CEP, logradouro) — no IFC4, SiteAddress (IfcPostalAddress); no IFC4X3_ADD2, Pset_Address"
          req.pset: "Pset_Address"
          req.propriedade.nome: "[ Country : Region : Town : PostalCode : AddressLines ]"
          req.dado.tipo: "[ IFCLABEL : IFCLABEL : IFCLABEL : IFCLABEL : IFCLABEL ]"
          req.propriedade.valor: "[ BR : RJ : Rio de Janeiro : 21941-909 : Athos da Silveira Ramos, 149 ]"

    - Indivíduo:
        nome: RQ_TER_013
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-02 - Objeto: Terreno - Requisito: Endereço do empreendimento (país, UF, município, CEP, logradouro) — no IFC4, SiteAddress (IfcPostalAddress); no IFC4X3_ADD2, Pset_Address"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_013"
          ids.nome: "BIM_BR - RQ_TER_013"
          req.instrução: "Em Fase: F5 - Código: C-02 - Objeto: Terreno - Requisito: Endereço do empreendimento (país, UF, município, CEP, logradouro) — no IFC4, SiteAddress (IfcPostalAddress); no IFC4X3_ADD2, Pset_Address"
          req.pset: "Pset_Address"
          req.propriedade.nome: "[ Country : Region : Town : PostalCode : AddressLines ]"
          req.dado.tipo: "[ IFCLABEL : IFCLABEL : IFCLABEL : IFCLABEL : IFCLABEL ]"
          req.propriedade.valor: "[ BR : RJ : Rio de Janeiro : 21941-909 : Athos da Silveira Ramos, 149 ]"

    - Indivíduo:
        nome: RQ_TER_014
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-02 - Objeto: Terreno - Requisito: Endereço do empreendimento (país, UF, município, CEP, logradouro) — no IFC4, SiteAddress (IfcPostalAddress); no IFC4X3_ADD2, Pset_Address"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_014"
          ids.nome: "BIM_BR - RQ_TER_014"
          req.instrução: "Em Fase: F6 - Código: C-02 - Objeto: Terreno - Requisito: Endereço do empreendimento (país, UF, município, CEP, logradouro) — no IFC4, SiteAddress (IfcPostalAddress); no IFC4X3_ADD2, Pset_Address"
          req.pset: "Pset_Address"
          req.propriedade.nome: "[ Country : Region : Town : PostalCode : AddressLines ]"
          req.dado.tipo: "[ IFCLABEL : IFCLABEL : IFCLABEL : IFCLABEL : IFCLABEL ]"
          req.propriedade.valor: "[ BR : RJ : Rio de Janeiro : 21941-909 : Athos da Silveira Ramos, 149 ]"

    - Indivíduo:
        nome: RQ_TER_015
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-02 - Objeto: Terreno - Requisito: Endereço do empreendimento (país, UF, município, CEP, logradouro) — no IFC4, SiteAddress (IfcPostalAddress); no IFC4X3_ADD2, Pset_Address"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_015"
          ids.nome: "BIM_BR - RQ_TER_015"
          req.instrução: "Em Fase: F7 - Código: C-02 - Objeto: Terreno - Requisito: Endereço do empreendimento (país, UF, município, CEP, logradouro) — no IFC4, SiteAddress (IfcPostalAddress); no IFC4X3_ADD2, Pset_Address"
          req.pset: "Pset_Address"
          req.propriedade.nome: "[ Country : Region : Town : PostalCode : AddressLines ]"
          req.dado.tipo: "[ IFCLABEL : IFCLABEL : IFCLABEL : IFCLABEL : IFCLABEL ]"
          req.propriedade.valor: "[ BR : RJ : Rio de Janeiro : 21941-909 : Athos da Silveira Ramos, 149 ]"

    - Indivíduo:
        nome: RQ_TER_016
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: C-02 - Objeto: Terreno - Requisito: G·3D·A"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_016"
          ids.nome: "BIM_BR - RQ_TER_016"
          req.instrução: "Em Fase: F0 - Código: C-02 - Objeto: Terreno - Requisito: G·3D·A"

    - Indivíduo:
        nome: RQ_TER_017
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F1 - Código: C-02 - Objeto: Terreno - Requisito: G·3D·A"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_017"
          ids.nome: "BIM_BR - RQ_TER_017"
          req.instrução: "Em Fase: F1 - Código: C-02 - Objeto: Terreno - Requisito: G·3D·A"

    - Indivíduo:
        nome: RQ_TER_018
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-02 - Objeto: Terreno - Requisito: G·3D·A"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_018"
          ids.nome: "BIM_BR - RQ_TER_018"
          req.instrução: "Em Fase: F2 - Código: C-02 - Objeto: Terreno - Requisito: G·3D·A"

    - Indivíduo:
        nome: RQ_TER_019
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-02 - Objeto: Terreno - Requisito: G·3D·A"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_019"
          ids.nome: "BIM_BR - RQ_TER_019"
          req.instrução: "Em Fase: F3 - Código: C-02 - Objeto: Terreno - Requisito: G·3D·A"

    - Indivíduo:
        nome: RQ_TER_020
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-02 - Objeto: Terreno - Requisito: E·3D·A"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_020"
          ids.nome: "BIM_BR - RQ_TER_020"
          req.instrução: "Em Fase: F4 - Código: C-02 - Objeto: Terreno - Requisito: E·3D·A"

    - Indivíduo:
        nome: RQ_TER_021
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-02 - Objeto: Terreno - Requisito: E·3D·A"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_021"
          ids.nome: "BIM_BR - RQ_TER_021"
          req.instrução: "Em Fase: F5 - Código: C-02 - Objeto: Terreno - Requisito: E·3D·A"

    - Indivíduo:
        nome: RQ_TER_022
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-02 - Objeto: Terreno - Requisito: E·3D·A"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_022"
          ids.nome: "BIM_BR - RQ_TER_022"
          req.instrução: "Em Fase: F6 - Código: C-02 - Objeto: Terreno - Requisito: E·3D·A"

    - Indivíduo:
        nome: RQ_TER_023
        classe: BR.A.Terreno
        Fatos:
          é.pertencente.a: "BR_Req_de_Terreno"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-02 - Objeto: Terreno - Requisito: E·3D·A"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_TER_023"
          ids.nome: "BIM_BR - RQ_TER_023"
          req.instrução: "Em Fase: F7 - Código: C-02 - Objeto: Terreno - Requisito: E·3D·A"

    - Indivíduo:
        nome: BR_Req_de_GIS
        classe: BR.Geo
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação do Georreferenciamento do Terreno. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_GIS"
          ids.nome: "BIM_BR - BR_Req_de_GIS"
          req.instrução: "Conteiner de especificação do Georreferenciamento do Terreno. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: RQ_GIS_001
        classe: BR.A.GIS
        Fatos:
          é.pertencente.a: "BR_Req_de_GIS"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: C-02 - Objeto: Terreno - Requisito: RefLatitude, RefLongitude, RefElevation."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.entidade.tipo: "IfcCompoundPlaneAngleMeasure"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "[ RefLatitude : RefLongitude : RefElevation ]"
          req.atributo.valor: "[ null : null : null ]"
          req.cardinalidade: "[ required : required : required ]"
          ids.id: "BIM_BR - RQ_GIS_001"
          ids.nome: "BIM_BR - RQ_GIS_001"
          req.instrução: "Em Fase: F0 - Código: C-02 - Objeto: Terreno - Requisito: RefLatitude, RefLongitude, RefElevation."

    - Indivíduo:
        nome: RQ_GIS_002
        classe: BR.A.GIS
        Fatos:
          é.pertencente.a: "BR_Req_de_GIS"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F1 - Código: C-02 - Objeto: Terreno - Requisito: RefLatitude, RefLongitude, RefElevation."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.entidade.tipo: "IfcCompoundPlaneAngleMeasure"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "[ RefLatitude : RefLongitude : RefElevation ]"
          req.atributo.valor: "[ null : null : null ]"
          req.cardinalidade: "[ required : required : required ]"
          ids.id: "BIM_BR - RQ_GIS_002"
          ids.nome: "BIM_BR - RQ_GIS_002"
          req.instrução: "Em Fase: F1 - Código: C-02 - Objeto: Terreno - Requisito: RefLatitude, RefLongitude, RefElevation."

    - Indivíduo:
        nome: RQ_GIS_003
        classe: BR.A.GIS
        Fatos:
          é.pertencente.a: "BR_Req_de_GIS"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-02 - Objeto: Terreno - Requisito: RefLatitude, RefLongitude, RefElevation."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.entidade.tipo: "IfcCompoundPlaneAngleMeasure"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "[ RefLatitude : RefLongitude : RefElevation ]"
          req.atributo.valor: "[ null : null : null ]"
          req.cardinalidade: "[ required : required : required ]"
          ids.id: "BIM_BR - RQ_GIS_003"
          ids.nome: "BIM_BR - RQ_GIS_003"
          req.instrução: "Em Fase: F2 - Código: C-02 - Objeto: Terreno - Requisito: RefLatitude, RefLongitude, RefElevation."

    - Indivíduo:
        nome: RQ_GIS_004
        classe: BR.A.GIS
        Fatos:
          é.pertencente.a: "BR_Req_de_GIS"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-02 - Objeto: Terreno - Requisito: RefLatitude, RefLongitude, RefElevation."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.entidade.tipo: "IfcCompoundPlaneAngleMeasure"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "[ RefLatitude : RefLongitude : RefElevation ]"
          req.atributo.valor: "[ null : null : null ]"
          req.cardinalidade: "[ required : required : required ]"
          ids.id: "BIM_BR - RQ_GIS_004"
          ids.nome: "BIM_BR - RQ_GIS_004"
          req.instrução: "Em Fase: F3 - Código: C-02 - Objeto: Terreno - Requisito: RefLatitude, RefLongitude, RefElevation."

    - Indivíduo:
        nome: RQ_GIS_005
        classe: BR.A.GIS
        Fatos:
          é.pertencente.a: "BR_Req_de_GIS"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-02 - Objeto: Terreno - Requisito: RefLatitude, RefLongitude, RefElevation."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.entidade.tipo: "IfcCompoundPlaneAngleMeasure"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "[ RefLatitude : RefLongitude : RefElevation ]"
          req.atributo.valor: "[ null : null : null ]"
          req.cardinalidade: "[ required : required : required ]"
          ids.id: "BIM_BR - RQ_GIS_005"
          ids.nome: "BIM_BR - RQ_GIS_005"
          req.instrução: "Em Fase: F4 - Código: C-02 - Objeto: Terreno - Requisito: RefLatitude, RefLongitude, RefElevation."

    - Indivíduo:
        nome: RQ_GIS_006
        classe: BR.A.GIS
        Fatos:
          é.pertencente.a: "BR_Req_de_GIS"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-02 - Objeto: Terreno - Requisito: RefLatitude, RefLongitude, RefElevation."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.entidade.tipo: "IfcCompoundPlaneAngleMeasure"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "[ RefLatitude : RefLongitude : RefElevation ]"
          req.atributo.valor: "[ null : null : null ]"
          req.cardinalidade: "[ required : required : required ]"
          ids.id: "BIM_BR - RQ_GIS_006"
          ids.nome: "BIM_BR - RQ_GIS_006"
          req.instrução: "Em Fase: F5 - Código: C-02 - Objeto: Terreno - Requisito: RefLatitude, RefLongitude, RefElevation."

    - Indivíduo:
        nome: RQ_GIS_007
        classe: BR.A.GIS
        Fatos:
          é.pertencente.a: "BR_Req_de_GIS"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-02 - Objeto: Terreno - Requisito: RefLatitude, RefLongitude, RefElevation."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.entidade.tipo: "IfcCompoundPlaneAngleMeasure"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "[ RefLatitude : RefLongitude : RefElevation ]"
          req.atributo.valor: "[ null : null : null ]"
          req.cardinalidade: "[ required : required : required ]"
          ids.id: "BIM_BR - RQ_GIS_007"
          ids.nome: "BIM_BR - RQ_GIS_007"
          req.instrução: "Em Fase: F6 - Código: C-02 - Objeto: Terreno - Requisito: RefLatitude, RefLongitude, RefElevation."

    - Indivíduo:
        nome: RQ_GIS_008
        classe: BR.A.GIS
        Fatos:
          é.pertencente.a: "BR_Req_de_GIS"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-02 - Objeto: Terreno - Requisito: RefLatitude, RefLongitude, RefElevation."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSITE"
          ids.entidade.tipo: "IfcCompoundPlaneAngleMeasure"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "[ RefLatitude : RefLongitude : RefElevation ]"
          req.atributo.valor: "[ null : null : null ]"
          req.cardinalidade: "[ required : required : required ]"
          ids.id: "BIM_BR - RQ_GIS_008"
          ids.nome: "BIM_BR - RQ_GIS_008"
          req.instrução: "Em Fase: F7 - Código: C-02 - Objeto: Terreno - Requisito: RefLatitude, RefLongitude, RefElevation."

    - Indivíduo:
        nome: RQ_GIS_009
        classe: BR.A.GIS
        Fatos:
          é.pertencente.a: "BR_Req_de_GIS"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-02 - Objeto: Terreno - Requisito: Cota elevação obrigatória. Coordenadas Norte e Leste obrigatórias. Escala Opcional."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCMAPCONVERSION"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "[ Northings : Eastings : OrthogonalHeight : Scale ]"
          req.atributo.valor: "[ null : null : null : null ]"
          req.cardinalidade: "[ required : required : required : optional ]"
          ids.id: "BIM_BR - RQ_GIS_009"
          ids.nome: "BIM_BR - RQ_GIS_009"
          req.instrução: "Em Fase: F3 - Código: C-02 - Objeto: Terreno - Requisito: Cota elevação obrigatória. Coordenadas Norte e Leste obrigatórias. Escala Opcional."

    - Indivíduo:
        nome: RQ_GIS_010
        classe: BR.A.GIS
        Fatos:
          é.pertencente.a: "BR_Req_de_GIS"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-02 - Objeto: Terreno - Requisito: Cota elevação obrigatória. Coordenadas Norte e Leste obrigatórias. Escala Opcional."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCMAPCONVERSION"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "[ Northings : Eastings : OrthogonalHeight : Scale ]"
          req.atributo.valor: "[ null : null : null : null ]"
          req.cardinalidade: "[ required : required : required : optional ]"
          ids.id: "BIM_BR - RQ_GIS_010"
          ids.nome: "BIM_BR - RQ_GIS_010"
          req.instrução: "Em Fase: F4 - Código: C-02 - Objeto: Terreno - Requisito: Cota elevação obrigatória. Coordenadas Norte e Leste obrigatórias. Escala Opcional."

    - Indivíduo:
        nome: RQ_GIS_011
        classe: BR.A.GIS
        Fatos:
          é.pertencente.a: "BR_Req_de_GIS"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-02 - Objeto: Terreno - Requisito: Cota elevação obrigatória. Coordenadas Norte e Leste obrigatórias. Escala Opcional."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCMAPCONVERSION"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "[ Northings : Eastings : OrthogonalHeight : Scale ]"
          req.atributo.valor: "[ null : null : null : null ]"
          req.cardinalidade: "[ required : required : required : optional ]"
          ids.id: "BIM_BR - RQ_GIS_011"
          ids.nome: "BIM_BR - RQ_GIS_011"
          req.instrução: "Em Fase: F5 - Código: C-02 - Objeto: Terreno - Requisito: Cota elevação obrigatória. Coordenadas Norte e Leste obrigatórias. Escala Opcional."

    - Indivíduo:
        nome: RQ_GIS_012
        classe: BR.A.GIS
        Fatos:
          é.pertencente.a: "BR_Req_de_GIS"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-02 - Objeto: Terreno - Requisito: Cota elevação obrigatória. Coordenadas Norte e Leste obrigatórias. Escala Opcional."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCMAPCONVERSION"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "[ Northings : Eastings : OrthogonalHeight : Scale ]"
          req.atributo.valor: "[ null : null : null : null ]"
          req.cardinalidade: "[ required : required : required : optional ]"
          ids.id: "BIM_BR - RQ_GIS_012"
          ids.nome: "BIM_BR - RQ_GIS_012"
          req.instrução: "Em Fase: F6 - Código: C-02 - Objeto: Terreno - Requisito: Cota elevação obrigatória. Coordenadas Norte e Leste obrigatórias. Escala Opcional."

    - Indivíduo:
        nome: RQ_GIS_013
        classe: BR.A.GIS
        Fatos:
          é.pertencente.a: "BR_Req_de_GIS"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-02 - Objeto: Terreno - Requisito: Cota elevação obrigatória. Coordenadas Norte e Leste obrigatórias. Escala Opcional."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCMAPCONVERSION"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "[ Northings : Eastings : OrthogonalHeight : Scale ]"
          req.atributo.valor: "[ null : null : null : null ]"
          req.cardinalidade: "[ required : required : required : optional ]"
          ids.id: "BIM_BR - RQ_GIS_013"
          ids.nome: "BIM_BR - RQ_GIS_013"
          req.instrução: "Em Fase: F7 - Código: C-02 - Objeto: Terreno - Requisito: Cota elevação obrigatória. Coordenadas Norte e Leste obrigatórias. Escala Opcional."

    - Indivíduo:
        nome: RQ_GIS_014
        classe: BR.A.GIS
        Fatos:
          é.pertencente.a: "BR_Req_de_GIS"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-02 - Objeto: Terreno - Requisito: EPSG da zona UTM de Rio de Janeiro."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECTEDCRS"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Name"
          req.atributo.valor: "EPSG:31983"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_GIS_014"
          ids.nome: "BIM_BR - RQ_GIS_014"
          req.instrução: "Em Fase: F3 - Código: C-02 - Objeto: Terreno - Requisito: EPSG da zona UTM de Rio de Janeiro."

    - Indivíduo:
        nome: RQ_GIS_015
        classe: BR.A.GIS
        Fatos:
          é.pertencente.a: "BR_Req_de_GIS"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-02 - Objeto: Terreno - Requisito: EPSG da zona UTM de Rio de Janeiro."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECTEDCRS"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Name"
          req.atributo.valor: "EPSG:31983"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_GIS_015"
          ids.nome: "BIM_BR - RQ_GIS_015"
          req.instrução: "Em Fase: F4 - Código: C-02 - Objeto: Terreno - Requisito: EPSG da zona UTM de Rio de Janeiro."

    - Indivíduo:
        nome: RQ_GIS_016
        classe: BR.A.GIS
        Fatos:
          é.pertencente.a: "BR_Req_de_GIS"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-02 - Objeto: Terreno - Requisito: EPSG da zona UTM de Rio de Janeiro."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECTEDCRS"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Name"
          req.atributo.valor: "EPSG:31983"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_GIS_016"
          ids.nome: "BIM_BR - RQ_GIS_016"
          req.instrução: "Em Fase: F5 - Código: C-02 - Objeto: Terreno - Requisito: EPSG da zona UTM de Rio de Janeiro."

    - Indivíduo:
        nome: RQ_GIS_017
        classe: BR.A.GIS
        Fatos:
          é.pertencente.a: "BR_Req_de_GIS"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-02 - Objeto: Terreno - Requisito: EPSG da zona UTM de Rio de Janeiro."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECTEDCRS"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Name"
          req.atributo.valor: "EPSG:31983"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_GIS_017"
          ids.nome: "BIM_BR - RQ_GIS_017"
          req.instrução: "Em Fase: F6 - Código: C-02 - Objeto: Terreno - Requisito: EPSG da zona UTM de Rio de Janeiro."

    - Indivíduo:
        nome: RQ_GIS_018
        classe: BR.A.GIS
        Fatos:
          é.pertencente.a: "BR_Req_de_GIS"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-02 - Objeto: Terreno - Requisito: EPSG da zona UTM de Rio de Janeiro."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCPROJECTEDCRS"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "1"
          req.atributo.nome: "Name"
          req.atributo.valor: "EPSG:31983"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_GIS_018"
          ids.nome: "BIM_BR - RQ_GIS_018"
          req.instrução: "Em Fase: F7 - Código: C-02 - Objeto: Terreno - Requisito: EPSG da zona UTM de Rio de Janeiro."

    - Indivíduo:
        nome: BR_Req_de_Ambiente
        classe: BR.Espacial
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação Funcional de Ambientes do projeto. Em Fase de desenvolvimento."
          ids.entidade.classe: "IFCSPACE"
          ids.id: "BIM_BR - BR_Req_de_Ambiente"

    - Indivíduo:
        nome: RQ_AMB_001
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Ambiente"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-05 - Objeto: Ambiente - Auditar valor de Height positiva em ambientes Quartos com altura constante (Exemplo)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "regex Quarto"
          req.atributo.nome: "Height"
          atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_AMB_001"
          ids.nome: "BIM_BR - RQ_AMB_001"
          req.instrução: "Em Fase: F3 - Código: C-05 - Objeto: Ambiente - Auditar valor de Height positiva em ambientes Quartos com altura constante (Exemplo)."
          req.pset: "Qto_SpaceBaseQuantities"
          req.propriedade.nome: "Height"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior ou igual a 3.0"

    - Indivíduo:
        nome: RQ_AMB_003
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Ambiente"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-05 - Objeto: Ambiente - Auditar valor de Height positiva em ambientes Quartos com altura constante (Exemplo)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "regex Quarto"
          req.atributo.nome: "Height"
          atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_AMB_003"
          ids.nome: "BIM_BR - RQ_AMB_003"
          req.instrução: "Em Fase: F4 - Código: C-05 - Objeto: Ambiente - Auditar valor de Height positiva em ambientes Quartos com altura constante (Exemplo)."
          req.pset: "Qto_SpaceBaseQuantities"
          req.propriedade.nome: "Height"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior ou igual a 3.0"

    - Indivíduo:
        nome: RQ_AMB_006
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Ambiente"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-05 - Objeto: Ambiente - Auditar valor de Height positiva em ambientes Quartos com altura constante (Exemplo)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "regex Quarto"
          req.atributo.nome: "Height"
          atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_AMB_006"
          ids.nome: "BIM_BR - RQ_AMB_006"
          req.instrução: "Em Fase: F5 - Código: C-05 - Objeto: Ambiente - Auditar valor de Height positiva em ambientes Quartos com altura constante (Exemplo)."
          req.pset: "Qto_SpaceBaseQuantities"
          req.propriedade.nome: "Height"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior ou igual a 3.0"

    - Indivíduo:
        nome: RQ_AMB_009
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Ambiente"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-05 - Objeto: Ambiente - Auditar valor de Height positiva em ambientes Quartos com altura constante (Exemplo)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "regex Quarto"
          req.atributo.nome: "Height"
          atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_AMB_009"
          ids.nome: "BIM_BR - RQ_AMB_009"
          req.instrução: "Em Fase: F6 - Código: C-05 - Objeto: Ambiente - Auditar valor de Height positiva em ambientes Quartos com altura constante (Exemplo)."
          req.pset: "Qto_SpaceBaseQuantities"
          req.propriedade.nome: "Height"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior ou igual a 3.0"

    - Indivíduo:
        nome: RQ_AMB_012
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Ambiente"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-05 - Objeto: Ambiente - Auditar valor de Height positiva em ambientes Quartos com altura constante (Exemplo)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "regex Quarto"
          req.atributo.nome: "Height"
          atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_AMB_012"
          ids.nome: "BIM_BR - RQ_AMB_012"
          req.instrução: "Em Fase: F7 - Código: C-05 - Objeto: Ambiente - Auditar valor de Height positiva em ambientes Quartos com altura constante (Exemplo)."
          req.pset: "Qto_SpaceBaseQuantities"
          req.propriedade.nome: "Height"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "maior ou igual a 3.0"

    - Indivíduo:
        nome: RQ_AMB_002
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Ambiente"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-05 - Objeto: Ambiente - Auditar valor de NetFloorArea maior a 9 m2 para os Quartos (Exemplo)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "regex Quarto"
          req.atributo.nome: "NetFloorArea"
          atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_AMB_002"
          ids.nome: "BIM_BR - RQ_AMB_002"
          req.instrução: "Em Fase: F4 - Código: C-05 - Objeto: Ambiente - Auditar valor de NetFloorArea maior a 9 m2 para os Quartos (Exemplo)."
          req.pset: "Qto_SpaceBaseQuantities"
          req.propriedade.nome: "NetFloorArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior ou igual a 9.0"

    - Indivíduo:
        nome: RQ_AMB_005
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Ambiente"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-05 - Objeto: Ambiente - Auditar valor de NetFloorArea maior a 9 m2 para os Quartos (Exemplo)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "regex Quarto"
          req.atributo.nome: "NetFloorArea"
          atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_AMB_005"
          ids.nome: "BIM_BR - RQ_AMB_005"
          req.instrução: "Em Fase: F5 - Código: C-05 - Objeto: Ambiente - Auditar valor de NetFloorArea maior a 9 m2 para os Quartos (Exemplo)."
          req.pset: "Qto_SpaceBaseQuantities"
          req.propriedade.nome: "NetFloorArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior ou igual a 9.0"

    - Indivíduo:
        nome: RQ_AMB_008
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Ambiente"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-05 - Objeto: Ambiente - Auditar valor de NetFloorArea maior a 9 m2 para os Quartos (Exemplo)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "regex Quarto"
          req.atributo.nome: "NetFloorArea"
          atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_AMB_008"
          ids.nome: "BIM_BR - RQ_AMB_008"
          req.instrução: "Em Fase: F6 - Código: C-05 - Objeto: Ambiente - Auditar valor de NetFloorArea maior a 9 m2 para os Quartos (Exemplo)."
          req.pset: "Qto_SpaceBaseQuantities"
          req.propriedade.nome: "NetFloorArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior ou igual a 9.0"

    - Indivíduo:
        nome: RQ_AMB_011
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Ambiente"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-05 - Objeto: Ambiente - Auditar valor de NetFloorArea maior a 9 m2 para os Quartos (Exemplo)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "regex Quarto"
          req.atributo.nome: "NetFloorArea"
          atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_AMB_011"
          ids.nome: "BIM_BR - RQ_AMB_011"
          req.instrução: "Em Fase: F7 - Código: C-05 - Objeto: Ambiente - Auditar valor de NetFloorArea maior a 9 m2 para os Quartos (Exemplo)."
          req.pset: "Qto_SpaceBaseQuantities"
          req.propriedade.nome: "NetFloorArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "maior ou igual a 9.0"

    - Indivíduo:
        nome: RQ_AMB_004
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Ambiente"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-05 - Objeto: Ambiente - Auditar valor de NetVolume maior a 27 m3 para os Quartos (Exemplo)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "regex Quarto"
          req.atributo.nome: "NetVolume"
          atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_AMB_004"
          ids.nome: "BIM_BR - RQ_AMB_004"
          req.instrução: "Em Fase: F4 - Código: C-05 - Objeto: Ambiente - Auditar valor de NetVolume maior a 27 m3 para os Quartos (Exemplo)."
          req.pset: "Qto_SpaceBaseQuantities"
          req.propriedade.nome: "NetVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "maior ou igual a 27.0"

    - Indivíduo:
        nome: RQ_AMB_007
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Ambiente"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-05 - Objeto: Ambiente - Auditar valor de NetVolume maior a 27 m3 para os Quartos (Exemplo)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "regex Quarto"
          req.atributo.nome: "NetVolume"
          atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_AMB_007"
          ids.nome: "BIM_BR - RQ_AMB_007"
          req.instrução: "Em Fase: F5 - Código: C-05 - Objeto: Ambiente - Auditar valor de NetVolume maior a 27 m3 para os Quartos (Exemplo)."
          req.pset: "Qto_SpaceBaseQuantities"
          req.propriedade.nome: "NetVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "maior ou igual a 27.0"

    - Indivíduo:
        nome: RQ_AMB_010
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Ambiente"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-05 - Objeto: Ambiente - Auditar valor de NetVolume maior a 27 m3 para os Quartos (Exemplo)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "regex Quarto"
          req.atributo.nome: "NetVolume"
          atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_AMB_010"
          ids.nome: "BIM_BR - RQ_AMB_010"
          req.instrução: "Em Fase: F6 - Código: C-05 - Objeto: Ambiente - Auditar valor de NetVolume maior a 27 m3 para os Quartos (Exemplo)."
          req.pset: "Qto_SpaceBaseQuantities"
          req.propriedade.nome: "NetVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "maior ou igual a 27.0"

    - Indivíduo:
        nome: RQ_AMB_013
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Ambiente"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-05 - Objeto: Ambiente - Auditar valor de NetVolume maior a 27 m3 para os Quartos (Exemplo)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "regex Quarto"
          req.atributo.nome: "NetVolume"
          atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_AMB_013"
          ids.nome: "BIM_BR - RQ_AMB_013"
          req.instrução: "Em Fase: F7 - Código: C-05 - Objeto: Ambiente - Auditar valor de NetVolume maior a 27 m3 para os Quartos (Exemplo)."
          req.pset: "Qto_SpaceBaseQuantities"
          req.propriedade.nome: "NetVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "maior ou igual a 27.0"

    - Indivíduo:
        nome: RQ_AMB_014
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Ambiente"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F1 - Código: C-05 - Objeto: Ambiente - Auditar valor de ObjectType ou propriedade declarada na ficha (A3.06). Código de tipo de ambiente definido em Programa de Necessidades."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_AMB_014"
          ids.nome: "BIM_BR - RQ_AMB_014"
          req.instrução: "Em Fase: F1 - Código: C-05 - Objeto: Ambiente - Auditar valor de ObjectType ou propriedade declarada na ficha (A3.06). Código de tipo de ambiente definido em Programa de Necessidades."
          req.pset: "Pset_SpaceCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "Código do tipo de ambiente em ObjectType ou em propriedade do órgão (RQ-6.11). Declarado na ficha, conferência técnica."

    - Indivíduo:
        nome: RQ_AMB_015
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Ambiente"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-05 - Objeto: Ambiente - Auditar valor de ObjectType ou propriedade declarada na ficha (A3.06). Código de tipo de ambiente definido em Programa de Necessidades."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_AMB_015"
          ids.nome: "BIM_BR - RQ_AMB_015"
          req.instrução: "Em Fase: F2 - Código: C-05 - Objeto: Ambiente - Auditar valor de ObjectType ou propriedade declarada na ficha (A3.06). Código de tipo de ambiente definido em Programa de Necessidades."
          req.pset: "Pset_SpaceCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "Código do tipo de ambiente em ObjectType ou em propriedade do órgão (RQ-6.11). Declarado na ficha, conferência técnica."

    - Indivíduo:
        nome: RQ_AMB_016
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Ambiente"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-05 - Objeto: Ambiente - Auditar valor de ObjectType ou propriedade declarada na ficha (A3.06). Código de tipo de ambiente definido em Programa de Necessidades."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_AMB_016"
          ids.nome: "BIM_BR - RQ_AMB_016"
          req.instrução: "Em Fase: F3 - Código: C-05 - Objeto: Ambiente - Auditar valor de ObjectType ou propriedade declarada na ficha (A3.06). Código de tipo de ambiente definido em Programa de Necessidades."
          req.pset: "Pset_SpaceCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "Código do tipo de ambiente em ObjectType ou em propriedade do órgão (RQ-6.11). Declarado na ficha, conferência técnica."

    - Indivíduo:
        nome: RQ_AMB_017
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Ambiente"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-05 - Objeto: Ambiente - Auditar valor de ObjectType ou propriedade declarada na ficha (A3.06). Código de tipo de ambiente definido em Programa de Necessidades."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_AMB_017"
          ids.nome: "BIM_BR - RQ_AMB_017"
          req.instrução: "Em Fase: F4 - Código: C-05 - Objeto: Ambiente - Auditar valor de ObjectType ou propriedade declarada na ficha (A3.06). Código de tipo de ambiente definido em Programa de Necessidades."
          req.pset: "Pset_SpaceCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "Código do tipo de ambiente em ObjectType ou em propriedade do órgão (RQ-6.11). Declarado na ficha, conferência técnica."

    - Indivíduo:
        nome: RQ_AMB_018
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Ambiente"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-05 - Objeto: Ambiente - Auditar valor de ObjectType ou propriedade declarada na ficha (A3.06). Código de tipo de ambiente definido em Programa de Necessidades."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_AMB_018"
          ids.nome: "BIM_BR - RQ_AMB_018"
          req.instrução: "Em Fase: F5 - Código: C-05 - Objeto: Ambiente - Auditar valor de ObjectType ou propriedade declarada na ficha (A3.06). Código de tipo de ambiente definido em Programa de Necessidades."
          req.pset: "Pset_SpaceCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "Código do tipo de ambiente em ObjectType ou em propriedade do órgão (RQ-6.11). Declarado na ficha, conferência técnica."

    - Indivíduo:
        nome: RQ_AMB_019
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Ambiente"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-05 - Objeto: Ambiente - Auditar valor de ObjectType ou propriedade declarada na ficha (A3.06). Código de tipo de ambiente definido em Programa de Necessidades."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_AMB_019"
          ids.nome: "BIM_BR - RQ_AMB_019"
          req.instrução: "Em Fase: F6 - Código: C-05 - Objeto: Ambiente - Auditar valor de ObjectType ou propriedade declarada na ficha (A3.06). Código de tipo de ambiente definido em Programa de Necessidades."
          req.pset: "Pset_SpaceCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "Código do tipo de ambiente em ObjectType ou em propriedade do órgão (RQ-6.11). Declarado na ficha, conferência técnica."

    - Indivíduo:
        nome: RQ_AMB_020
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Ambiente"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-05 - Objeto: Ambiente - Auditar valor de ObjectType ou propriedade declarada na ficha (A3.06). Código de tipo de ambiente definido em Programa de Necessidades."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_AMB_020"
          ids.nome: "BIM_BR - RQ_AMB_020"
          req.instrução: "Em Fase: F7 - Código: C-05 - Objeto: Ambiente - Auditar valor de ObjectType ou propriedade declarada na ficha (A3.06). Código de tipo de ambiente definido em Programa de Necessidades."
          req.pset: "Pset_SpaceCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "Código do tipo de ambiente em ObjectType ou em propriedade do órgão (RQ-6.11). Declarado na ficha, conferência técnica."

    - Indivíduo:
        nome: RQ_AMB_021
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-03 - Objeto: Edificação"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-4A"
          req.classificação.código: "Regex 4A(\.[0-9]{2})+"
          ids.id: "BIM_BR - RQ_AMB_021"
          ids.nome: "BIM_BR - RQ_AMB_021"
          req.instrução: "Em Fase: F2 - Código: C-03 - Objeto: Edificação"

    - Indivíduo:
        nome: RQ_AMB_022
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-03 - Objeto: Edificação"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-4A"
          req.classificação.código: "Regex 4A(\.[0-9]{2})+"
          ids.id: "BIM_BR - RQ_AMB_022"
          ids.nome: "BIM_BR - RQ_AMB_022"
          req.instrução: "Em Fase: F3 - Código: C-03 - Objeto: Edificação"

    - Indivíduo:
        nome: RQ_AMB_023
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-03 - Objeto: Edificação"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-4A"
          req.classificação.código: "Regex 4A(\.[0-9]{2})+"
          ids.id: "BIM_BR - RQ_AMB_023"
          ids.nome: "BIM_BR - RQ_AMB_023"
          req.instrução: "Em Fase: F4 - Código: C-03 - Objeto: Edificação"

    - Indivíduo:
        nome: RQ_AMB_024
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-03 - Objeto: Edificação"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-4A"
          req.classificação.código: "Regex 4A(\.[0-9]{2})+"
          ids.id: "BIM_BR - RQ_AMB_024"
          ids.nome: "BIM_BR - RQ_AMB_024"
          req.instrução: "Em Fase: F5 - Código: C-03 - Objeto: Edificação"

    - Indivíduo:
        nome: RQ_AMB_025
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-03 - Objeto: Edificação"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-4A"
          req.classificação.código: "Regex 4A(\.[0-9]{2})+"
          ids.id: "BIM_BR - RQ_AMB_025"
          ids.nome: "BIM_BR - RQ_AMB_025"
          req.instrução: "Em Fase: F6 - Código: C-03 - Objeto: Edificação"

    - Indivíduo:
        nome: RQ_AMB_026
        classe: BR.A.Ambiente
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-03 - Objeto: Edificação"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCSPACE"
          ids.parte.de: "IFCBUILDINGSTOREY"
          ids.relativo.de: "IFCRELAGGREGATES"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-4A"
          req.classificação.código: "Regex 4A(\.[0-9]{2})+"
          ids.id: "BIM_BR - RQ_AMB_026"
          ids.nome: "BIM_BR - RQ_AMB_026"
          req.instrução: "Em Fase: F7 - Código: C-03 - Objeto: Edificação"

    - Indivíduo:
        nome: BR_Req_de_Edificação
        classe: BR.Predial
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação Gerais do Predio. Em Fase de desenvolvimento."
          ids.entidade.classe: "IFCBUILDING"
          ids.id: "BIM_BR - BR_Req_de_Edificação"

    - Indivíduo:
        nome: RQ_EDI_001
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: C-03 - Objeto: Edificação - Nome da edificação ou do conjunto de blocos."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "LongName"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_EDI_001"
          ids.nome: "BIM_BR - RQ_EDI_001"
          req.instrução: "Em Fase: F0 - Código: C-03 - Objeto: Edificação - Nome da edificação ou do conjunto de blocos."

    - Indivíduo:
        nome: RQ_EDI_002
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F1 - Código: C-03 - Objeto: Edificação - Nome da edificação ou do conjunto de blocos."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "LongName"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_EDI_002"
          ids.nome: "BIM_BR - RQ_EDI_002"
          req.instrução: "Em Fase: F1 - Código: C-03 - Objeto: Edificação - Nome da edificação ou do conjunto de blocos."

    - Indivíduo:
        nome: RQ_EDI_003
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-03 - Objeto: Edificação - Nome da edificação ou do conjunto de blocos."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "LongName"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_EDI_003"
          ids.nome: "BIM_BR - RQ_EDI_003"
          req.instrução: "Em Fase: F2 - Código: C-03 - Objeto: Edificação - Nome da edificação ou do conjunto de blocos."

    - Indivíduo:
        nome: RQ_EDI_004
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-03 - Objeto: Edificação - Nome da edificação ou do conjunto de blocos."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "LongName"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_EDI_004"
          ids.nome: "BIM_BR - RQ_EDI_004"
          req.instrução: "Em Fase: F3 - Código: C-03 - Objeto: Edificação - Nome da edificação ou do conjunto de blocos."

    - Indivíduo:
        nome: RQ_EDI_006
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-03 - Objeto: Edificação - Nome da edificação ou do conjunto de blocos."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "LongName"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_EDI_006"
          ids.nome: "BIM_BR - RQ_EDI_006"
          req.instrução: "Em Fase: F4 - Código: C-03 - Objeto: Edificação - Nome da edificação ou do conjunto de blocos."

    - Indivíduo:
        nome: RQ_EDI_008
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-03 - Objeto: Edificação - Nome da edificação ou do conjunto de blocos."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "LongName"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_EDI_008"
          ids.nome: "BIM_BR - RQ_EDI_008"
          req.instrução: "Em Fase: F5 - Código: C-03 - Objeto: Edificação - Nome da edificação ou do conjunto de blocos."

    - Indivíduo:
        nome: RQ_EDI_010
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-03 - Objeto: Edificação - Nome da edificação ou do conjunto de blocos."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "LongName"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_EDI_010"
          ids.nome: "BIM_BR - RQ_EDI_010"
          req.instrução: "Em Fase: F6 - Código: C-03 - Objeto: Edificação - Nome da edificação ou do conjunto de blocos."

    - Indivíduo:
        nome: RQ_EDI_012
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-03 - Objeto: Edificação - Nome da edificação ou do conjunto de blocos."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "LongName"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_EDI_012"
          ids.nome: "BIM_BR - RQ_EDI_012"
          req.instrução: "Em Fase: F7 - Código: C-03 - Objeto: Edificação - Nome da edificação ou do conjunto de blocos."

    - Indivíduo:
        nome: RQ_EDI_005
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-03 - Objeto: Edificação - Elevação do prédio."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "ElevationOfRefHeight"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_EDI_005"
          ids.nome: "BIM_BR - RQ_EDI_005"
          req.instrução: "Em Fase: F3 - Código: C-03 - Objeto: Edificação - Elevação do prédio."

    - Indivíduo:
        nome: RQ_EDI_007
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-03 - Objeto: Edificação - Elevação do prédio."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "ElevationOfRefHeight"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_EDI_007"
          ids.nome: "BIM_BR - RQ_EDI_007"
          req.instrução: "Em Fase: F4 - Código: C-03 - Objeto: Edificação - Elevação do prédio."

    - Indivíduo:
        nome: RQ_EDI_009
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-03 - Objeto: Edificação - Elevação do prédio."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "ElevationOfRefHeight"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_EDI_009"
          ids.nome: "BIM_BR - RQ_EDI_009"
          req.instrução: "Em Fase: F5 - Código: C-03 - Objeto: Edificação - Elevação do prédio."

    - Indivíduo:
        nome: RQ_EDI_011
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-03 - Objeto: Edificação - Elevação do prédio."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "ElevationOfRefHeight"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_EDI_011"
          ids.nome: "BIM_BR - RQ_EDI_011"
          req.instrução: "Em Fase: F6 - Código: C-03 - Objeto: Edificação - Elevação do prédio."

    - Indivíduo:
        nome: RQ_EDI_013
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-03 - Objeto: Edificação - Elevação do prédio."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "ElevationOfRefHeight"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_EDI_013"
          ids.nome: "BIM_BR - RQ_EDI_013"
          req.instrução: "Em Fase: F7 - Código: C-03 - Objeto: Edificação - Elevação do prédio."

    - Indivíduo:
        nome: RQ_EDI_014
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F1 - Código: C-03 - Objeto: Edificação"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "SINAPI"
          req.classificação.código: "Regex [0-9]{1,6}"
          ids.id: "BIM_BR - RQ_EDI_014"
          ids.nome: "BIM_BR - RQ_EDI_014"
          req.instrução: "Em Fase: F1 - Código: C-03 - Objeto: Edificação"

    - Indivíduo:
        nome: RQ_EDI_015
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-03 - Objeto: Edificação"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT NBR 15965-6:2022 - 4U"
          req.classificação.código: "Regex 4U(\.[0-9]{2})+"
          ids.id: "BIM_BR - RQ_EDI_015"
          ids.nome: "BIM_BR - RQ_EDI_015"
          req.instrução: "Em Fase: F2 - Código: C-03 - Objeto: Edificação"

    - Indivíduo:
        nome: RQ_EDI_016
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-03 - Objeto: Edificação"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT NBR 15965-6:2022 - 4U"
          req.classificação.código: "Regex 4U(\.[0-9]{2})+"
          ids.id: "BIM_BR - RQ_EDI_016"
          ids.nome: "BIM_BR - RQ_EDI_016"
          req.instrução: "Em Fase: F3 - Código: C-03 - Objeto: Edificação"

    - Indivíduo:
        nome: RQ_EDI_017
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-03 - Objeto: Edificação"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT NBR 15965-6:2022 - 4U"
          req.classificação.código: "Regex 4U(\.[0-9]{2})+"
          ids.id: "BIM_BR - RQ_EDI_017"
          ids.nome: "BIM_BR - RQ_EDI_017"
          req.instrução: "Em Fase: F4 - Código: C-03 - Objeto: Edificação"

    - Indivíduo:
        nome: RQ_EDI_018
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-03 - Objeto: Edificação"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT NBR 15965-6:2022 - 4U"
          req.classificação.código: "Regex 4U(\.[0-9]{2})+"
          ids.id: "BIM_BR - RQ_EDI_018"
          ids.nome: "BIM_BR - RQ_EDI_018"
          req.instrução: "Em Fase: F5 - Código: C-03 - Objeto: Edificação"

    - Indivíduo:
        nome: RQ_EDI_019
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-03 - Objeto: Edificação"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT NBR 15965-6:2022 - 4U"
          req.classificação.código: "Regex 4U(\.[0-9]{2})+"
          ids.id: "BIM_BR - RQ_EDI_019"
          ids.nome: "BIM_BR - RQ_EDI_019"
          req.instrução: "Em Fase: F6 - Código: C-03 - Objeto: Edificação"

    - Indivíduo:
        nome: RQ_EDI_020
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-03 - Objeto: Edificação"
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT NBR 15965-6:2022 - 4U"
          req.classificação.código: "Regex 4U(\.[0-9]{2})+"
          ids.id: "BIM_BR - RQ_EDI_020"
          ids.nome: "BIM_BR - RQ_EDI_020"
          req.instrução: "Em Fase: F7 - Código: C-03 - Objeto: Edificação"

    - Indivíduo:
        nome: RQ_EDI_021
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: C-03 - Objeto: Edificação - Uso da edificação com valores possíveis associados à NBR 15965."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT NBR 15965-6:2022 - 4U"
          req.classificação.código: "Regex 4U(\.[0-9]{2})+"
          ids.id: "BIM_BR - RQ_EDI_021"
          ids.nome: "BIM_BR - RQ_EDI_021"
          req.instrução: "Em Fase: F0 - Código: C-03 - Objeto: Edificação - Uso da edificação com valores possíveis associados à NBR 15965."
          req.pset: "Pset_BuildingCommon"
          req.propriedade.nome: "OccupancyType"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ Residencial 4U.26 : Comercial 4U.34 : Institucional 4U.02.14.14 : Industrial 4U.14 : Educacional 4U.70 : Saúde 4U.74 : Militar 4U.66.34 : Uso Misto 4U.26.18 ]"

    - Indivíduo:
        nome: RQ_EDI_022
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F1 - Código: C-03 - Objeto: Edificação - Uso da edificação com valores possíveis associados à NBR 15965."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT NBR 15965-6:2022 - 4U"
          req.classificação.código: "Regex 4U(\.[0-9]{2})+"
          ids.id: "BIM_BR - RQ_EDI_022"
          ids.nome: "BIM_BR - RQ_EDI_022"
          req.instrução: "Em Fase: F1 - Código: C-03 - Objeto: Edificação - Uso da edificação com valores possíveis associados à NBR 15965."
          req.pset: "Pset_BuildingCommon"
          req.propriedade.nome: "OccupancyType"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ Residencial 4U.26 : Comercial 4U.34 : Institucional 4U.02.14.14 : Industrial 4U.14 : Educacional 4U.70 : Saúde 4U.74 : Militar 4U.66.34 : Uso Misto 4U.26.18 ]"

    - Indivíduo:
        nome: RQ_EDI_023
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-03 - Objeto: Edificação - Uso da edificação com valores possíveis associados à NBR 15965."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT NBR 15965-6:2022 - 4U"
          req.classificação.código: "Regex 4U(\.[0-9]{2})+"
          ids.id: "BIM_BR - RQ_EDI_023"
          ids.nome: "BIM_BR - RQ_EDI_023"
          req.instrução: "Em Fase: F2 - Código: C-03 - Objeto: Edificação - Uso da edificação com valores possíveis associados à NBR 15965."
          req.pset: "Pset_BuildingCommon"
          req.propriedade.nome: "OccupancyType"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ Residencial 4U.26 : Comercial 4U.34 : Institucional 4U.02.14.14 : Industrial 4U.14 : Educacional 4U.70 : Saúde 4U.74 : Militar 4U.66.34 : Uso Misto 4U.26.18 ]"

    - Indivíduo:
        nome: RQ_EDI_024
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-03 - Objeto: Edificação - Uso da edificação com valores possíveis associados à NBR 15965."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT NBR 15965-6:2022 - 4U"
          req.classificação.código: "Regex 4U(\.[0-9]{2})+"
          ids.id: "BIM_BR - RQ_EDI_024"
          ids.nome: "BIM_BR - RQ_EDI_024"
          req.instrução: "Em Fase: F3 - Código: C-03 - Objeto: Edificação - Uso da edificação com valores possíveis associados à NBR 15965."
          req.pset: "Pset_BuildingCommon"
          req.propriedade.nome: "OccupancyType"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ Residencial 4U.26 : Comercial 4U.34 : Institucional 4U.02.14.14 : Industrial 4U.14 : Educacional 4U.70 : Saúde 4U.74 : Militar 4U.66.34 : Uso Misto 4U.26.18 ]"

    - Indivíduo:
        nome: RQ_EDI_025
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-03 - Objeto: Edificação - Uso da edificação com valores possíveis associados à NBR 15965."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT NBR 15965-6:2022 - 4U"
          req.classificação.código: "Regex 4U(\.[0-9]{2})+"
          ids.id: "BIM_BR - RQ_EDI_025"
          ids.nome: "BIM_BR - RQ_EDI_025"
          req.instrução: "Em Fase: F4 - Código: C-03 - Objeto: Edificação - Uso da edificação com valores possíveis associados à NBR 15965."
          req.pset: "Pset_BuildingCommon"
          req.propriedade.nome: "OccupancyType"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ Residencial 4U.26 : Comercial 4U.34 : Institucional 4U.02.14.14 : Industrial 4U.14 : Educacional 4U.70 : Saúde 4U.74 : Militar 4U.66.34 : Uso Misto 4U.26.18 ]"

    - Indivíduo:
        nome: RQ_EDI_026
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-03 - Objeto: Edificação - Uso da edificação com valores possíveis associados à NBR 15965."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT NBR 15965-6:2022 - 4U"
          req.classificação.código: "Regex 4U(\.[0-9]{2})+"
          ids.id: "BIM_BR - RQ_EDI_026"
          ids.nome: "BIM_BR - RQ_EDI_026"
          req.instrução: "Em Fase: F5 - Código: C-03 - Objeto: Edificação - Uso da edificação com valores possíveis associados à NBR 15965."
          req.pset: "Pset_BuildingCommon"
          req.propriedade.nome: "OccupancyType"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ Residencial 4U.26 : Comercial 4U.34 : Institucional 4U.02.14.14 : Industrial 4U.14 : Educacional 4U.70 : Saúde 4U.74 : Militar 4U.66.34 : Uso Misto 4U.26.18 ]"

    - Indivíduo:
        nome: RQ_EDI_027
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-03 - Objeto: Edificação - Uso da edificação com valores possíveis associados à NBR 15965."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT NBR 15965-6:2022 - 4U"
          req.classificação.código: "Regex 4U(\.[0-9]{2})+"
          ids.id: "BIM_BR - RQ_EDI_027"
          ids.nome: "BIM_BR - RQ_EDI_027"
          req.instrução: "Em Fase: F6 - Código: C-03 - Objeto: Edificação - Uso da edificação com valores possíveis associados à NBR 15965."
          req.pset: "Pset_BuildingCommon"
          req.propriedade.nome: "OccupancyType"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ Residencial 4U.26 : Comercial 4U.34 : Institucional 4U.02.14.14 : Industrial 4U.14 : Educacional 4U.70 : Saúde 4U.74 : Militar 4U.66.34 : Uso Misto 4U.26.18 ]"

    - Indivíduo:
        nome: RQ_EDI_028
        classe: BR.A.Edificação
        Fatos:
          é.pertencente.a: "BR_Req_de_Edificação"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-03 - Objeto: Edificação - Uso da edificação com valores possíveis associados à NBR 15965."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDING"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "ABNT NBR 15965-6:2022 - 4U"
          req.classificação.código: "Regex 4U(\.[0-9]{2})+"
          ids.id: "BIM_BR - RQ_EDI_028"
          ids.nome: "BIM_BR - RQ_EDI_028"
          req.instrução: "Em Fase: F7 - Código: C-03 - Objeto: Edificação - Uso da edificação com valores possíveis associados à NBR 15965."
          req.pset: "Pset_BuildingCommon"
          req.propriedade.nome: "OccupancyType"
          req.propriedade.tipo: "IFCLABEL"
          req.propriedade.valor: "[ Residencial 4U.26 : Comercial 4U.34 : Institucional 4U.02.14.14 : Industrial 4U.14 : Educacional 4U.70 : Saúde 4U.74 : Militar 4U.66.34 : Uso Misto 4U.26.18 ]"

    - Indivíduo:
        nome: BR_Req_de_Pavimento
        classe: BR.Predial
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação dos Pavimentos do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4"
          ids.entidade.classe: "IFCBUILDINGSTOREY"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Pavimento"
          ids.nome: "BIM_BR - BR_Req_de_Pavimento"

    - Indivíduo:
        nome: RQ_PAV_001
        classe: BR.A.Edificação.Pavimento
        Fatos:
          é.pertencente.a: "BR_Req_de_Pavimento"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: C-04 - Objeto: Pavimento - Cota real."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Elevation"
          req.atributo.valor: "presente"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PAV_001"
          ids.nome: "BIM_BR - RQ_PAV_001"
          req.instrução: "Em Fase: F0 - Código: C-04 - Objeto: Pavimento - Cota real."

    - Indivíduo:
        nome: RQ_PAV_002
        classe: BR.A.Edificação.Pavimento
        Fatos:
          é.pertencente.a: "BR_Req_de_Pavimento"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F1 - Código: C-04 - Objeto: Pavimento - Cota real."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Elevation"
          req.atributo.valor: "presente"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PAV_002"
          ids.nome: "BIM_BR - RQ_PAV_002"
          req.instrução: "Em Fase: F1 - Código: C-04 - Objeto: Pavimento - Cota real."

    - Indivíduo:
        nome: RQ_PAV_003
        classe: BR.A.Edificação.Pavimento
        Fatos:
          é.pertencente.a: "BR_Req_de_Pavimento"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-04 - Objeto: Pavimento - Cota real."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Elevation"
          req.atributo.valor: "presente"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PAV_003"
          ids.nome: "BIM_BR - RQ_PAV_003"
          req.instrução: "Em Fase: F2 - Código: C-04 - Objeto: Pavimento - Cota real."

    - Indivíduo:
        nome: RQ_PAV_004
        classe: BR.A.Edificação.Pavimento
        Fatos:
          é.pertencente.a: "BR_Req_de_Pavimento"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-04 - Objeto: Pavimento - Cota real."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Elevation"
          req.atributo.valor: "presente"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PAV_004"
          ids.nome: "BIM_BR - RQ_PAV_004"
          req.instrução: "Em Fase: F3 - Código: C-04 - Objeto: Pavimento - Cota real."

    - Indivíduo:
        nome: RQ_PAV_005
        classe: BR.A.Edificação.Pavimento
        Fatos:
          é.pertencente.a: "BR_Req_de_Pavimento"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-04 - Objeto: Pavimento - Cota real."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Elevation"
          req.atributo.valor: "presente"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PAV_005"
          ids.nome: "BIM_BR - RQ_PAV_005"
          req.instrução: "Em Fase: F4 - Código: C-04 - Objeto: Pavimento - Cota real."

    - Indivíduo:
        nome: RQ_PAV_006
        classe: BR.A.Edificação.Pavimento
        Fatos:
          é.pertencente.a: "BR_Req_de_Pavimento"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-04 - Objeto: Pavimento - Cota real."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Elevation"
          req.atributo.valor: "presente"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PAV_006"
          ids.nome: "BIM_BR - RQ_PAV_006"
          req.instrução: "Em Fase: F5 - Código: C-04 - Objeto: Pavimento - Cota real."

    - Indivíduo:
        nome: RQ_PAV_007
        classe: BR.A.Edificação.Pavimento
        Fatos:
          é.pertencente.a: "BR_Req_de_Pavimento"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-04 - Objeto: Pavimento - Cota real."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Elevation"
          req.atributo.valor: "presente"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PAV_007"
          ids.nome: "BIM_BR - RQ_PAV_007"
          req.instrução: "Em Fase: F6 - Código: C-04 - Objeto: Pavimento - Cota real."

    - Indivíduo:
        nome: RQ_PAV_008
        classe: BR.A.Edificação.Pavimento
        Fatos:
          é.pertencente.a: "BR_Req_de_Pavimento"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-04 - Objeto: Pavimento - Cota real."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Elevation"
          req.atributo.valor: "presente"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PAV_008"
          ids.nome: "BIM_BR - RQ_PAV_008"
          req.instrução: "Em Fase: F7 - Código: C-04 - Objeto: Pavimento - Cota real."

    - Indivíduo:
        nome: RQ_PAV_009
        classe: BR.A.Edificação.Pavimento
        Fatos:
          é.pertencente.a: "BR_Req_de_Pavimento"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: C-04 - Objeto: Pavimento - Nome definido com controle de Regex."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Regex (Subsolo|Pav. Tipo|Pav. Técnico|Térreo|Cobertura|Pavto [0-9]+|Andar [0-9]+|[0-9]+[°º] Pavto)"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PAV_009"
          ids.nome: "BIM_BR - RQ_PAV_009"
          req.instrução: "Em Fase: F0 - Código: C-04 - Objeto: Pavimento - Nome definido com controle de Regex."

    - Indivíduo:
        nome: RQ_PAV_010
        classe: BR.A.Edificação.Pavimento
        Fatos:
          é.pertencente.a: "BR_Req_de_Pavimento"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F1 - Código: C-04 - Objeto: Pavimento - Nome definido com controle de Regex."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Regex (Subsolo|Pav. Tipo|Pav. Técnico|Térreo|Cobertura|Pavto [0-9]+|Andar [0-9]+|[0-9]+[°º] Pavto)"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PAV_010"
          ids.nome: "BIM_BR - RQ_PAV_010"
          req.instrução: "Em Fase: F1 - Código: C-04 - Objeto: Pavimento - Nome definido com controle de Regex."

    - Indivíduo:
        nome: RQ_PAV_011
        classe: BR.A.Edificação.Pavimento
        Fatos:
          é.pertencente.a: "BR_Req_de_Pavimento"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: C-04 - Objeto: Pavimento - Nome definido com controle de Regex."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Regex (Subsolo|Pav. Tipo|Pav. Técnico|Térreo|Cobertura|Pavto [0-9]+|Andar [0-9]+|[0-9]+[°º] Pavto)"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PAV_011"
          ids.nome: "BIM_BR - RQ_PAV_011"
          req.instrução: "Em Fase: F2 - Código: C-04 - Objeto: Pavimento - Nome definido com controle de Regex."

    - Indivíduo:
        nome: RQ_PAV_012
        classe: BR.A.Edificação.Pavimento
        Fatos:
          é.pertencente.a: "BR_Req_de_Pavimento"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: C-04 - Objeto: Pavimento - Nome definido com controle de Regex."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Regex (Subsolo|Pav. Tipo|Pav. Técnico|Térreo|Cobertura|Pavto [0-9]+|Andar [0-9]+|[0-9]+[°º] Pavto)"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PAV_012"
          ids.nome: "BIM_BR - RQ_PAV_012"
          req.instrução: "Em Fase: F3 - Código: C-04 - Objeto: Pavimento - Nome definido com controle de Regex."

    - Indivíduo:
        nome: RQ_PAV_013
        classe: BR.A.Edificação.Pavimento
        Fatos:
          é.pertencente.a: "BR_Req_de_Pavimento"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: C-04 - Objeto: Pavimento - Nome definido com controle de Regex."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Regex (Subsolo|Pav. Tipo|Pav. Técnico|Térreo|Cobertura|Pavto [0-9]+|Andar [0-9]+|[0-9]+[°º] Pavto)"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PAV_013"
          ids.nome: "BIM_BR - RQ_PAV_013"
          req.instrução: "Em Fase: F4 - Código: C-04 - Objeto: Pavimento - Nome definido com controle de Regex."

    - Indivíduo:
        nome: RQ_PAV_014
        classe: BR.A.Edificação.Pavimento
        Fatos:
          é.pertencente.a: "BR_Req_de_Pavimento"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: C-04 - Objeto: Pavimento - Nome definido com controle de Regex."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Regex (Subsolo|Pav. Tipo|Pav. Técnico|Térreo|Cobertura|Pavto [0-9]+|Andar [0-9]+|[0-9]+[°º] Pavto)"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PAV_014"
          ids.nome: "BIM_BR - RQ_PAV_014"
          req.instrução: "Em Fase: F5 - Código: C-04 - Objeto: Pavimento - Nome definido com controle de Regex."

    - Indivíduo:
        nome: RQ_PAV_015
        classe: BR.A.Edificação.Pavimento
        Fatos:
          é.pertencente.a: "BR_Req_de_Pavimento"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: C-04 - Objeto: Pavimento - Nome definido com controle de Regex."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Regex (Subsolo|Pav. Tipo|Pav. Técnico|Térreo|Cobertura|Pavto [0-9]+|Andar [0-9]+|[0-9]+[°º] Pavto)"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PAV_015"
          ids.nome: "BIM_BR - RQ_PAV_015"
          req.instrução: "Em Fase: F6 - Código: C-04 - Objeto: Pavimento - Nome definido com controle de Regex."

    - Indivíduo:
        nome: RQ_PAV_016
        classe: BR.A.Edificação.Pavimento
        Fatos:
          é.pertencente.a: "BR_Req_de_Pavimento"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: C-04 - Objeto: Pavimento - Nome definido com controle de Regex."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "Regex (Subsolo|Pav. Tipo|Pav. Técnico|Térreo|Cobertura|Pavto [0-9]+|Andar [0-9]+|[0-9]+[°º] Pavto)"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - RQ_PAV_016"
          ids.nome: "BIM_BR - RQ_PAV_016"
          req.instrução: "Em Fase: F7 - Código: C-04 - Objeto: Pavimento - Nome definido com controle de Regex."

    - Indivíduo:
        nome: BR_Req_de_Parede
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação das Paredes do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4"
          ids.entidade.classe: "IFCWALL"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Parede"
          ids.nome: "BIM_BR - BR_Req_de_Parede"

    - Indivíduo:
        nome: RQ_PAR_001
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação Externa - Tratar: IDS_F3 - Detalhe: Propriedade Pset_WallCommon.IsExternal (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_001"
          ids.nome: "BIM_BR - RQ_PAR_001"
          req.instrução: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação Externa - Tratar: IDS_F3 - Detalhe: Propriedade Pset_WallCommon.IsExternal (IFCBOOLEAN)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: RQ_PAR_002
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação Externa - Tratar: IDS_F4 - Detalhe: Propriedade Pset_WallCommon.IsExternal (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_002"
          ids.nome: "BIM_BR - RQ_PAR_002"
          req.instrução: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação Externa - Tratar: IDS_F4 - Detalhe: Propriedade Pset_WallCommon.IsExternal (IFCBOOLEAN)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: RQ_PAR_003
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação Externa - Tratar: IDS_F5 - Detalhe: Propriedade Pset_WallCommon.IsExternal (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_003"
          ids.nome: "BIM_BR - RQ_PAR_003"
          req.instrução: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação Externa - Tratar: IDS_F5 - Detalhe: Propriedade Pset_WallCommon.IsExternal (IFCBOOLEAN)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: RQ_PAR_004
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação Externa - Tratar: IDS_F6 - Detalhe: Propriedade Pset_WallCommon.IsExternal (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_004"
          ids.nome: "BIM_BR - RQ_PAR_004"
          req.instrução: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação Externa - Tratar: IDS_F6 - Detalhe: Propriedade Pset_WallCommon.IsExternal (IFCBOOLEAN)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "TRUE"

    - Indivíduo:
        nome: RQ_PAR_005
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação Interna - Tratar: IDS_F3 - Detalhe: Propriedade Pset_WallCommon.IsExternal (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_005"
          ids.nome: "BIM_BR - RQ_PAR_005"
          req.instrução: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação Interna - Tratar: IDS_F3 - Detalhe: Propriedade Pset_WallCommon.IsExternal (IFCBOOLEAN)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"

    - Indivíduo:
        nome: RQ_PAR_006
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação Interna - Tratar: IDS_F4 - Detalhe: Propriedade Pset_WallCommon.IsExternal (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_006"
          ids.nome: "BIM_BR - RQ_PAR_006"
          req.instrução: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação Interna - Tratar: IDS_F4 - Detalhe: Propriedade Pset_WallCommon.IsExternal (IFCBOOLEAN)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"

    - Indivíduo:
        nome: RQ_PAR_007
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação Interna - Tratar: IDS_F5 - Detalhe: Propriedade Pset_WallCommon.IsExternal (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_007"
          ids.nome: "BIM_BR - RQ_PAR_007"
          req.instrução: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação Interna - Tratar: IDS_F5 - Detalhe: Propriedade Pset_WallCommon.IsExternal (IFCBOOLEAN)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"

    - Indivíduo:
        nome: RQ_PAR_008
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação Interna - Tratar: IDS_F6 - Detalhe: Propriedade Pset_WallCommon.IsExternal (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_008"
          ids.nome: "BIM_BR - RQ_PAR_008"
          req.instrução: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação Interna - Tratar: IDS_F6 - Detalhe: Propriedade Pset_WallCommon.IsExternal (IFCBOOLEAN)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "IsExternal"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"

    - Indivíduo:
        nome: RQ_PAR_009
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F3 - Detalhe: Propriedade Pset_WallCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_009"
          ids.nome: "BIM_BR - RQ_PAR_009"
          req.instrução: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F3 - Detalhe: Propriedade Pset_WallCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"

    - Indivíduo:
        nome: RQ_PAR_010
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F4 - Detalhe: Propriedade Pset_WallCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_010"
          ids.nome: "BIM_BR - RQ_PAR_010"
          req.instrução: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F4 - Detalhe: Propriedade Pset_WallCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"

    - Indivíduo:
        nome: RQ_PAR_011
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F5 - Detalhe: Propriedade Pset_WallCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_011"
          ids.nome: "BIM_BR - RQ_PAR_011"
          req.instrução: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F5 - Detalhe: Propriedade Pset_WallCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"

    - Indivíduo:
        nome: RQ_PAR_012
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F6 - Detalhe: Propriedade Pset_WallCommon.LoadBearing (IFCBOOLEAN)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_012"
          ids.nome: "BIM_BR - RQ_PAR_012"
          req.instrução: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F6 - Detalhe: Propriedade Pset_WallCommon.LoadBearing (IFCBOOLEAN)."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "LoadBearing"
          req.dado.tipo: "IFCBOOLEAN"
          req.propriedade.valor: "FALSE"

    - Indivíduo:
        nome: RQ_PAR_013
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F3 - Detalhe: Propriedade Qto_WallBaseQuantities.NetSideArea (IFCAREAMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_013"
          ids.nome: "BIM_BR - RQ_PAR_013"
          req.instrução: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F3 - Detalhe: Propriedade Qto_WallBaseQuantities.NetSideArea (IFCAREAMEASURE)."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "NetSideArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "> 0"

    - Indivíduo:
        nome: RQ_PAR_014
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F4 - Detalhe: Propriedade Qto_WallBaseQuantities.NetSideArea (IFCAREAMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_014"
          ids.nome: "BIM_BR - RQ_PAR_014"
          req.instrução: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F4 - Detalhe: Propriedade Qto_WallBaseQuantities.NetSideArea (IFCAREAMEASURE)."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "NetSideArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "> 0"

    - Indivíduo:
        nome: RQ_PAR_015
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F5 - Detalhe: Propriedade Qto_WallBaseQuantities.NetSideArea (IFCAREAMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_015"
          ids.nome: "BIM_BR - RQ_PAR_015"
          req.instrução: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F5 - Detalhe: Propriedade Qto_WallBaseQuantities.NetSideArea (IFCAREAMEASURE)."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "NetSideArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "> 0"

    - Indivíduo:
        nome: RQ_PAR_016
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F6 - Detalhe: Propriedade Qto_WallBaseQuantities.NetSideArea (IFCAREAMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_016"
          ids.nome: "BIM_BR - RQ_PAR_016"
          req.instrução: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F6 - Detalhe: Propriedade Qto_WallBaseQuantities.NetSideArea (IFCAREAMEASURE)."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "NetSideArea"
          req.dado.tipo: "IFCAREAMEASURE"
          req.propriedade.valor: "> 0"

    - Indivíduo:
        nome: RQ_PAR_017
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F4 - Detalhe: Propriedade Qto_WallBaseQuantities.NetVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_017"
          ids.nome: "BIM_BR - RQ_PAR_017"
          req.instrução: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F4 - Detalhe: Propriedade Qto_WallBaseQuantities.NetVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "NetVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "> 0"

    - Indivíduo:
        nome: RQ_PAR_018
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F5 - Detalhe: Propriedade Qto_WallBaseQuantities.NetVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_018"
          ids.nome: "BIM_BR - RQ_PAR_018"
          req.instrução: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F5 - Detalhe: Propriedade Qto_WallBaseQuantities.NetVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "NetVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "> 0"

    - Indivíduo:
        nome: RQ_PAR_019
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F6 - Detalhe: Propriedade Qto_WallBaseQuantities.NetVolume (IFCVOLUMEMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_019"
          ids.nome: "BIM_BR - RQ_PAR_019"
          req.instrução: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F6 - Detalhe: Propriedade Qto_WallBaseQuantities.NetVolume (IFCVOLUMEMEASURE)."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "NetVolume"
          req.dado.tipo: "IFCVOLUMEMEASURE"
          req.propriedade.valor: "> 0"

    - Indivíduo:
        nome: RQ_PAR_020
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F3 - Detalhe: Propriedade Qto_WallBaseQuantities.Width (IFCLENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_020"
          ids.nome: "BIM_BR - RQ_PAR_020"
          req.instrução: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F3 - Detalhe: Propriedade Qto_WallBaseQuantities.Width (IFCLENGTHMEASURE)."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "Width"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "> 0.09"

    - Indivíduo:
        nome: RQ_PAR_021
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F4 - Detalhe: Propriedade Qto_WallBaseQuantities.Width (IFCLENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_021"
          ids.nome: "BIM_BR - RQ_PAR_021"
          req.instrução: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F4 - Detalhe: Propriedade Qto_WallBaseQuantities.Width (IFCLENGTHMEASURE)."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "Width"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "> 0.09"

    - Indivíduo:
        nome: RQ_PAR_022
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F5 - Detalhe: Propriedade Qto_WallBaseQuantities.Width (IFCLENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_022"
          ids.nome: "BIM_BR - RQ_PAR_022"
          req.instrução: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F5 - Detalhe: Propriedade Qto_WallBaseQuantities.Width (IFCLENGTHMEASURE)."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "Width"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "> 0.09"

    - Indivíduo:
        nome: RQ_PAR_023
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F6 - Detalhe: Propriedade Qto_WallBaseQuantities.Width (IFCLENGTHMEASURE)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_023"
          ids.nome: "BIM_BR - RQ_PAR_023"
          req.instrução: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F6 - Detalhe: Propriedade Qto_WallBaseQuantities.Width (IFCLENGTHMEASURE)."
          req.pset: "Qto_WallBaseQuantities"
          req.propriedade.nome: "Width"
          req.dado.tipo: "IFCLENGTHMEASURE"
          req.propriedade.valor: "> 0.09"

    - Indivíduo:
        nome: RQ_PAR_024
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_EAP - Detalhe: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_024"
          ids.nome: "BIM_BR - RQ_PAR_024"
          req.instrução: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_EAP - Detalhe: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "[ PAR_10 |  PAR_15 |  PAR_20 ]"

    - Indivíduo:
        nome: RQ_PAR_025
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_EAP - Detalhe: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_025"
          ids.nome: "BIM_BR - RQ_PAR_025"
          req.instrução: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_EAP - Detalhe: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "[ PAR_10 |  PAR_15 |  PAR_20 ]"

    - Indivíduo:
        nome: RQ_PAR_026
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_EAP - Detalhe: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_026"
          ids.nome: "BIM_BR - RQ_PAR_026"
          req.instrução: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_EAP - Detalhe: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "[ PAR_10 |  PAR_15 |  PAR_20 ]"

    - Indivíduo:
        nome: RQ_PAR_027
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_CEX - Detalhe: Só com U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_027"
          ids.nome: "BIM_BR - RQ_PAR_027"
          req.instrução: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_CEX - Detalhe: Só com U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "[ PAR_10 |  PAR_15 |  PAR_20 ]"

    - Indivíduo:
        nome: RQ_PAR_028
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_CEX - Detalhe: Só com U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_028"
          ids.nome: "BIM_BR - RQ_PAR_028"
          req.instrução: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_CEX - Detalhe: Só com U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "[ PAR_10 |  PAR_15 |  PAR_20 ]"

    - Indivíduo:
        nome: RQ_PAR_029
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_EAP - Detalhe: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_029"
          ids.nome: "BIM_BR - RQ_PAR_029"
          req.instrução: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_EAP - Detalhe: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "[ PAR_10 |  PAR_15 |  PAR_20 ]"

    - Indivíduo:
        nome: RQ_PAR_030
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_CEX - Detalhe: Só com U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_030"
          ids.nome: "BIM_BR - RQ_PAR_030"
          req.instrução: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_CEX - Detalhe: Só com U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "[ PAR_10 |  PAR_15 |  PAR_20 ]"

    - Indivíduo:
        nome: RQ_PAR_031
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_CEX - Detalhe: Só com U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_031"
          ids.nome: "BIM_BR - RQ_PAR_031"
          req.instrução: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_CEX - Detalhe: Só com U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          req.pset: "Pset_WallCommon"
          req.propriedade.nome: "Reference"
          req.propriedade.tipo: "IFCIDENTIFIER"
          req.propriedade.valor: "[ PAR_10 |  PAR_15 |  PAR_20 ]"

    - Indivíduo:
        nome: RQ_PAR_032
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: A-01 - Objeto: Parede de vedação - Tratar: Esquema - Detalhe: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_032"
          ids.nome: "BIM_BR - RQ_PAR_032"
          req.instrução: "Em Fase: F0 - Código: A-01 - Objeto: Parede de vedação - Tratar: Esquema - Detalhe: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."

    - Indivíduo:
        nome: RQ_PAR_033
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F0 - Detalhe: Atributo exigido (presença)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_033"
          ids.nome: "BIM_BR - RQ_PAR_033"
          req.instrução: "Em Fase: F0 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F0 - Detalhe: Atributo exigido (presença)."

    - Indivíduo:
        nome: RQ_PAR_034
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F0 - Detalhe: Atributo exigido (presença)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_034"
          ids.nome: "BIM_BR - RQ_PAR_034"
          req.instrução: "Em Fase: F0 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F0 - Detalhe: Atributo exigido (presença)."

    - Indivíduo:
        nome: RQ_PAR_035
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: A-01 - Objeto: Parede de vedação - Tratar: Esquema - Detalhe: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_035"
          ids.nome: "BIM_BR - RQ_PAR_035"
          req.instrução: "Em Fase: F2 - Código: A-01 - Objeto: Parede de vedação - Tratar: Esquema - Detalhe: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."

    - Indivíduo:
        nome: RQ_PAR_036
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F2 - Detalhe: Atributo exigido (presença)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_036"
          ids.nome: "BIM_BR - RQ_PAR_036"
          req.instrução: "Em Fase: F2 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F2 - Detalhe: Atributo exigido (presença)."

    - Indivíduo:
        nome: RQ_PAR_037
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: Esquema - Detalhe: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_037"
          ids.nome: "BIM_BR - RQ_PAR_037"
          req.instrução: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: Esquema - Detalhe: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."

    - Indivíduo:
        nome: RQ_PAR_038
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F3 - Detalhe: Atributo exigido (presença)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_038"
          ids.nome: "BIM_BR - RQ_PAR_038"
          req.instrução: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F3 - Detalhe: Atributo exigido (presença)."

    - Indivíduo:
        nome: RQ_PAR_039
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F3 - Detalhe: Atributo exigido (presença)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_039"
          ids.nome: "BIM_BR - RQ_PAR_039"
          req.instrução: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F3 - Detalhe: Atributo exigido (presença)."

    - Indivíduo:
        nome: RQ_PAR_040
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: Esquema - Detalhe: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_040"
          ids.nome: "BIM_BR - RQ_PAR_040"
          req.instrução: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: Esquema - Detalhe: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."

    - Indivíduo:
        nome: RQ_PAR_041
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F4 - Detalhe: Atributo exigido (presença)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_041"
          ids.nome: "BIM_BR - RQ_PAR_041"
          req.instrução: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F4 - Detalhe: Atributo exigido (presença)."

    - Indivíduo:
        nome: RQ_PAR_042
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F4 - Detalhe: Atributo exigido (presença)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_042"
          ids.nome: "BIM_BR - RQ_PAR_042"
          req.instrução: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F4 - Detalhe: Atributo exigido (presença)."

    - Indivíduo:
        nome: RQ_PAR_043
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: Esquema - Detalhe: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_043"
          ids.nome: "BIM_BR - RQ_PAR_043"
          req.instrução: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: Esquema - Detalhe: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."

    - Indivíduo:
        nome: RQ_PAR_044
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F5 - Detalhe: Atributo exigido (presença)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_044"
          ids.nome: "BIM_BR - RQ_PAR_044"
          req.instrução: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F5 - Detalhe: Atributo exigido (presença)."

    - Indivíduo:
        nome: RQ_PAR_045
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F5 - Detalhe: Atributo exigido (presença)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_045"
          ids.nome: "BIM_BR - RQ_PAR_045"
          req.instrução: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F5 - Detalhe: Atributo exigido (presença)."

    - Indivíduo:
        nome: RQ_PAR_046
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: Esquema - Detalhe: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_046"
          ids.nome: "BIM_BR - RQ_PAR_046"
          req.instrução: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: Esquema - Detalhe: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."

    - Indivíduo:
        nome: RQ_PAR_047
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F6 - Detalhe: Atributo exigido (presença)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_047"
          ids.nome: "BIM_BR - RQ_PAR_047"
          req.instrução: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F6 - Detalhe: Atributo exigido (presença)."

    - Indivíduo:
        nome: RQ_PAR_048
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F6 - Detalhe: Atributo exigido (presença)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_048"
          ids.nome: "BIM_BR - RQ_PAR_048"
          req.instrução: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F6 - Detalhe: Atributo exigido (presença)."

    - Indivíduo:
        nome: RQ_PAR_049
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: A-01 - Objeto: Parede de vedação - Tratar: Esquema - Detalhe: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_049"
          ids.nome: "BIM_BR - RQ_PAR_049"
          req.instrução: "Em Fase: F7 - Código: A-01 - Objeto: Parede de vedação - Tratar: Esquema - Detalhe: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."

    - Indivíduo:
        nome: RQ_PAR_050
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F7 - Detalhe: Atributo exigido (presença)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_050"
          ids.nome: "BIM_BR - RQ_PAR_050"
          req.instrução: "Em Fase: F7 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F7 - Detalhe: Atributo exigido (presença)."

    - Indivíduo:
        nome: RQ_PAR_051
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F7 - Detalhe: Atributo exigido (presença)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_051"
          ids.nome: "BIM_BR - RQ_PAR_051"
          req.instrução: "Em Fase: F7 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F7 - Detalhe: Atributo exigido (presença)."

    - Indivíduo:
        nome: RQ_PAR_052
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F0 - Detalhe: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12); código da tabela de correspondência, admitido o nível superior quando o sistema não detalhar (RQ-6.13), conferidos pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_052"
          ids.nome: "BIM_BR - RQ_PAR_052"
          req.instrução: "Em Fase: F0 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F0 - Detalhe: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12); código da tabela de correspondência, admitido o nível superior quando o sistema não detalhar (RQ-6.13), conferidos pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: RQ_PAR_053
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F3 - Detalhe: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12); código da tabela de correspondência, admitido o nível superior quando o sistema não detalhar (RQ-6.13), conferidos pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_053"
          ids.nome: "BIM_BR - RQ_PAR_053"
          req.instrução: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F3 - Detalhe: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12); código da tabela de correspondência, admitido o nível superior quando o sistema não detalhar (RQ-6.13), conferidos pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: RQ_PAR_054
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F4 - Detalhe: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12); código da tabela de correspondência, admitido o nível superior quando o sistema não detalhar (RQ-6.13), conferidos pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_054"
          ids.nome: "BIM_BR - RQ_PAR_054"
          req.instrução: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F4 - Detalhe: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12); código da tabela de correspondência, admitido o nível superior quando o sistema não detalhar (RQ-6.13), conferidos pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: RQ_PAR_055
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F5 - Detalhe: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12); código da tabela de correspondência, admitido o nível superior quando o sistema não detalhar (RQ-6.13), conferidos pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_055"
          ids.nome: "BIM_BR - RQ_PAR_055"
          req.instrução: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F5 - Detalhe: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12); código da tabela de correspondência, admitido o nível superior quando o sistema não detalhar (RQ-6.13), conferidos pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: RQ_PAR_056
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F6 - Detalhe: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12); código da tabela de correspondência, admitido o nível superior quando o sistema não detalhar (RQ-6.13), conferidos pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_056"
          ids.nome: "BIM_BR - RQ_PAR_056"
          req.instrução: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F6 - Detalhe: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12); código da tabela de correspondência, admitido o nível superior quando o sistema não detalhar (RQ-6.13), conferidos pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: RQ_PAR_057
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F7 - Detalhe: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12); código da tabela de correspondência, admitido o nível superior quando o sistema não detalhar (RQ-6.13), conferidos pela parte requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_057"
          ids.nome: "BIM_BR - RQ_PAR_057"
          req.instrução: "Em Fase: F7 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F7 - Detalhe: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12); código da tabela de correspondência, admitido o nível superior quando o sistema não detalhar (RQ-6.13), conferidos pela parte requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: RQ_PAR_058
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F0 - Detalhe: partOf IfcBuildingStorey."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_058"
          ids.nome: "BIM_BR - RQ_PAR_058"
          req.instrução: "Em Fase: F0 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F0 - Detalhe: partOf IfcBuildingStorey."

    - Indivíduo:
        nome: RQ_PAR_059
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F2 - Detalhe: partOf IfcBuildingStorey."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_059"
          ids.nome: "BIM_BR - RQ_PAR_059"
          req.instrução: "Em Fase: F2 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F2 - Detalhe: partOf IfcBuildingStorey."

    - Indivíduo:
        nome: RQ_PAR_060
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F3 - Detalhe: partOf IfcBuildingStorey."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_060"
          ids.nome: "BIM_BR - RQ_PAR_060"
          req.instrução: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F3 - Detalhe: partOf IfcBuildingStorey."

    - Indivíduo:
        nome: RQ_PAR_061
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F4 - Detalhe: partOf IfcBuildingStorey."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_061"
          ids.nome: "BIM_BR - RQ_PAR_061"
          req.instrução: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F4 - Detalhe: partOf IfcBuildingStorey."

    - Indivíduo:
        nome: RQ_PAR_062
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F5 - Detalhe: partOf IfcBuildingStorey."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_062"
          ids.nome: "BIM_BR - RQ_PAR_062"
          req.instrução: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F5 - Detalhe: partOf IfcBuildingStorey."

    - Indivíduo:
        nome: RQ_PAR_063
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F6 - Detalhe: partOf IfcBuildingStorey."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_063"
          ids.nome: "BIM_BR - RQ_PAR_063"
          req.instrução: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F6 - Detalhe: partOf IfcBuildingStorey."

    - Indivíduo:
        nome: RQ_PAR_064
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F7 - Detalhe: partOf IfcBuildingStorey."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_064"
          ids.nome: "BIM_BR - RQ_PAR_064"
          req.instrução: "Em Fase: F7 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F7 - Detalhe: partOf IfcBuildingStorey."

    - Indivíduo:
        nome: RQ_PAR_065
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: A-01 - Objeto: Parede de vedação - Tratar: Verificação_G - Detalhe: Informação geométrica — verificação de coordenação/inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_065"
          ids.nome: "BIM_BR - RQ_PAR_065"
          req.instrução: "Em Fase: F0 - Código: A-01 - Objeto: Parede de vedação - Tratar: Verificação_G - Detalhe: Informação geométrica — verificação de coordenação/inspeção, não IDS."

    - Indivíduo:
        nome: RQ_PAR_066
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: A-01 - Objeto: Parede de vedação - Tratar: Verificação_G - Detalhe: Informação geométrica — verificação de coordenação/inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_066"
          ids.nome: "BIM_BR - RQ_PAR_066"
          req.instrução: "Em Fase: F2 - Código: A-01 - Objeto: Parede de vedação - Tratar: Verificação_G - Detalhe: Informação geométrica — verificação de coordenação/inspeção, não IDS."

    - Indivíduo:
        nome: RQ_PAR_067
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: Verificação_G - Detalhe: Informação geométrica — verificação de coordenação/inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_067"
          ids.nome: "BIM_BR - RQ_PAR_067"
          req.instrução: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: Verificação_G - Detalhe: Informação geométrica — verificação de coordenação/inspeção, não IDS."

    - Indivíduo:
        nome: RQ_PAR_068
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: Verificação_G - Detalhe: Informação geométrica — verificação de coordenação/inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_068"
          ids.nome: "BIM_BR - RQ_PAR_068"
          req.instrução: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: Verificação_G - Detalhe: Informação geométrica — verificação de coordenação/inspeção, não IDS."

    - Indivíduo:
        nome: RQ_PAR_069
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: Verificação_G - Detalhe: Informação geométrica — verificação de coordenação/inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_069"
          ids.nome: "BIM_BR - RQ_PAR_069"
          req.instrução: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: Verificação_G - Detalhe: Informação geométrica — verificação de coordenação/inspeção, não IDS."

    - Indivíduo:
        nome: RQ_PAR_070
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: Verificação_G - Detalhe: Informação geométrica — verificação de coordenação/inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_070"
          ids.nome: "BIM_BR - RQ_PAR_070"
          req.instrução: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: Verificação_G - Detalhe: Informação geométrica — verificação de coordenação/inspeção, não IDS."

    - Indivíduo:
        nome: RQ_PAR_071
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: A-01 - Objeto: Parede de vedação - Tratar: Verificação_G - Detalhe: Informação geométrica — verificação de coordenação/inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_071"
          ids.nome: "BIM_BR - RQ_PAR_071"
          req.instrução: "Em Fase: F7 - Código: A-01 - Objeto: Parede de vedação - Tratar: Verificação_G - Detalhe: Informação geométrica — verificação de coordenação/inspeção, não IDS."

    - Indivíduo:
        nome: RQ_PAR_072
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F3 - Detalhe: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_072"
          ids.nome: "BIM_BR - RQ_PAR_072"
          req.instrução: "Em Fase: F3 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F3 - Detalhe: Presença de material; composição verificada na Verificação_T."

    - Indivíduo:
        nome: RQ_PAR_073
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F4 - Detalhe: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_073"
          ids.nome: "BIM_BR - RQ_PAR_073"
          req.instrução: "Em Fase: F4 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F4 - Detalhe: Presença de material; composição verificada na Verificação_T."

    - Indivíduo:
        nome: RQ_PAR_074
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F5 - Detalhe: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_074"
          ids.nome: "BIM_BR - RQ_PAR_074"
          req.instrução: "Em Fase: F5 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F5 - Detalhe: Presença de material; composição verificada na Verificação_T."

    - Indivíduo:
        nome: RQ_PAR_075
        classe: BR.A.Parede
        Fatos:
          é.pertencente.a: "BR_Req_de_Parede"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F6 - Detalhe: Presença de material; composição verificada na Verificação_T."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCWALL"
          ids.entidade.tipo: "[ STANDARD | PARTITIONING ]"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.relativo.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.02(\.[0-9]{2})*"
          ids.id: "BIM_BR - RQ_PAR_075"
          ids.nome: "BIM_BR - RQ_PAR_075"
          req.instrução: "Em Fase: F6 - Código: A-01 - Objeto: Parede de vedação - Tratar: IDS_F6 - Detalhe: Presença de material; composição verificada na Verificação_T."

    - Indivíduo:
        nome: BR_Req_de_Cobertura
        classe: BR.Arquitetura
        Fatos:
          é.pertencente.a: "BR_Req_Nacional"
          ids.descrição: "Conteiner de especificação das Coberturas e Telhados do projeto. Em Fase de desenvolvimento."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - BR_Req_de_Cobertura"
          ids.nome: "BIM_BR - BR_Req_de_Cobertura"
          req.instrução: "Conteiner de especificação das Coberturas e Telhados do projeto. Em Fase de desenvolvimento."

    - Indivíduo:
        nome: Req_COB_001
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_001"
          ids.nome: "BIM_BR - Req_COB_001"
          req.instrução: "Em Fase: F3 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          req.pset: "CPset_CoberturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"

    - Indivíduo:
        nome: Req_COB_002
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_002"
          ids.nome: "BIM_BR - Req_COB_002"
          req.instrução: "Em Fase: F4 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          req.pset: "CPset_CoberturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"

    - Indivíduo:
        nome: Req_COB_003
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_003"
          ids.nome: "BIM_BR - Req_COB_003"
          req.instrução: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          req.pset: "CPset_CoberturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"

    - Indivíduo:
        nome: Req_COB_004
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_004"
          ids.nome: "BIM_BR - Req_COB_004"
          req.instrução: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_EAP - Requisito: Só com U-06, U-08, U-09 ou U-10 ativado (RQ-6.15) - Verificado por IDS complementar."
          req.pset: "CPset_CoberturaCustomizados"
          req.propriedade.nome: "CodigoEAP"
          req.propriedade.tipo: "IFCLABEL"

    - Indivíduo:
        nome: Req_COB_005
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_005"
          ids.nome: "BIM_BR - Req_COB_005"
          req.instrução: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          req.pset: "CPset_CoberturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"

    - Indivíduo:
        nome: Req_COB_006
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_006"
          ids.nome: "BIM_BR - Req_COB_006"
          req.instrução: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          req.pset: "CPset_CoberturaCustomizados"
          req.propriedade.nome: "DataConclusao"
          req.propriedade.tipo: "IFCLABEL"

    - Indivíduo:
        nome: Req_COB_007
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_007"
          ids.nome: "BIM_BR - Req_COB_007"
          req.instrução: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          req.pset: "CPset_CoberturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"

    - Indivíduo:
        nome: Req_COB_008
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_008"
          ids.nome: "BIM_BR - Req_COB_008"
          req.instrução: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_CEX - Requisito: Só com U-10 ativado (RQ-10.14) - Verificado por IDS complementar."
          req.pset: "CPset_CoberturaCustomizados"
          req.propriedade.nome: "StatusExecucao"
          req.propriedade.tipo: "IFCLABEL"

    - Indivíduo:
        nome: Req_COB_009
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Esquema - Requisito: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_009"
          ids.nome: "BIM_BR - Req_COB_009"
          req.instrução: "Em Fase: F0 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Esquema - Requisito: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."

    - Indivíduo:
        nome: Req_COB_010
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Esquema - Requisito: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_010"
          ids.nome: "BIM_BR - Req_COB_010"
          req.instrução: "Em Fase: F2 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Esquema - Requisito: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."

    - Indivíduo:
        nome: Req_COB_011
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Esquema - Requisito: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_011"
          ids.nome: "BIM_BR - Req_COB_011"
          req.instrução: "Em Fase: F3 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Esquema - Requisito: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."

    - Indivíduo:
        nome: Req_COB_012
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Esquema - Requisito: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_012"
          ids.nome: "BIM_BR - Req_COB_012"
          req.instrução: "Em Fase: F4 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Esquema - Requisito: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."

    - Indivíduo:
        nome: Req_COB_013
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Esquema - Requisito: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_013"
          ids.nome: "BIM_BR - Req_COB_013"
          req.instrução: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Esquema - Requisito: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."

    - Indivíduo:
        nome: Req_COB_014
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Esquema - Requisito: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_014"
          ids.nome: "BIM_BR - Req_COB_014"
          req.instrução: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Esquema - Requisito: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."

    - Indivíduo:
        nome: Req_COB_015
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Esquema - Requisito: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "GlobalId"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_015"
          ids.nome: "BIM_BR - Req_COB_015"
          req.instrução: "Em Fase: F7 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Esquema - Requisito: GlobalId obrigatório - Estabilidade entre revisões verificada por comparação (Verificação_T)."

    - Indivíduo:
        nome: Req_COB_016
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F0 - Requisito: Atributo deve estar presente."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_016"
          ids.nome: "BIM_BR - Req_COB_016"
          req.instrução: "Em Fase: F0 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F0 - Requisito: Atributo deve estar presente."

    - Indivíduo:
        nome: Req_COB_017
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F2 - Requisito: Atributo deve estar presente."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_017"
          ids.nome: "BIM_BR - Req_COB_017"
          req.instrução: "Em Fase: F2 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F2 - Requisito: Atributo deve estar presente."

    - Indivíduo:
        nome: Req_COB_018
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F3 - Requisito: Atributo deve estar presente."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_018"
          ids.nome: "BIM_BR - Req_COB_018"
          req.instrução: "Em Fase: F3 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F3 - Requisito: Atributo deve estar presente."

    - Indivíduo:
        nome: Req_COB_019
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F4 - Requisito: Atributo deve estar presente."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_019"
          ids.nome: "BIM_BR - Req_COB_019"
          req.instrução: "Em Fase: F4 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F4 - Requisito: Atributo deve estar presente."

    - Indivíduo:
        nome: Req_COB_020
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F5 - Requisito: Atributo deve estar presente."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_020"
          ids.nome: "BIM_BR - Req_COB_020"
          req.instrução: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F5 - Requisito: Atributo deve estar presente."

    - Indivíduo:
        nome: Req_COB_021
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F6 - Requisito: Atributo deve estar presente."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_021"
          ids.nome: "BIM_BR - Req_COB_021"
          req.instrução: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F6 - Requisito: Atributo deve estar presente."

    - Indivíduo:
        nome: Req_COB_022
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F7 - Requisito: Atributo deve estar presente."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "Name"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_022"
          ids.nome: "BIM_BR - Req_COB_022"
          req.instrução: "Em Fase: F7 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F7 - Requisito: Atributo deve estar presente."

    - Indivíduo:
        nome: Req_COB_023
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F0 - Requisito: Atributo deve estar presente."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_023"
          ids.nome: "BIM_BR - Req_COB_023"
          req.instrução: "Em Fase: F0 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F0 - Requisito: Atributo deve estar presente."

    - Indivíduo:
        nome: Req_COB_024
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F3 - Requisito: Atributo deve estar presente."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_024"
          ids.nome: "BIM_BR - Req_COB_024"
          req.instrução: "Em Fase: F3 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F3 - Requisito: Atributo deve estar presente."

    - Indivíduo:
        nome: Req_COB_025
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F4 - Requisito: Atributo deve estar presente."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_025"
          ids.nome: "BIM_BR - Req_COB_025"
          req.instrução: "Em Fase: F4 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F4 - Requisito: Atributo deve estar presente."

    - Indivíduo:
        nome: Req_COB_026
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F5 - Requisito: Atributo deve estar presente."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_026"
          ids.nome: "BIM_BR - Req_COB_026"
          req.instrução: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F5 - Requisito: Atributo deve estar presente."

    - Indivíduo:
        nome: Req_COB_027
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F6 - Requisito: Atributo deve estar presente."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_027"
          ids.nome: "BIM_BR - Req_COB_027"
          req.instrução: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F6 - Requisito: Atributo deve estar presente."

    - Indivíduo:
        nome: Req_COB_028
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F7 - Requisito: Atributo deve estar presente."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "PredefinedType"
          req.atributo.valor: "null"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_028"
          ids.nome: "BIM_BR - Req_COB_028"
          req.instrução: "Em Fase: F7 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F7 - Requisito: Atributo deve estar presente."

    - Indivíduo:
        nome: Req_COB_029
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F0 - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "null"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.04(\.[0-9]{2})*"
          ids.id: "BIM_BR - Req_COB_029"
          ids.nome: "BIM_BR - Req_COB_029"
          req.instrução: "Em Fase: F0 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F0 - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_COB_030
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F3 - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "null"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.04(\.[0-9]{2})*"
          ids.id: "BIM_BR - Req_COB_030"
          ids.nome: "BIM_BR - Req_COB_030"
          req.instrução: "Em Fase: F3 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F3 - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_COB_031
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F4 - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "null"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.04(\.[0-9]{2})*"
          ids.id: "BIM_BR - Req_COB_031"
          ids.nome: "BIM_BR - Req_COB_031"
          req.instrução: "Em Fase: F4 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F4 - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_COB_032
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F5 - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "null"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.04(\.[0-9]{2})*"
          ids.id: "BIM_BR - Req_COB_032"
          ids.nome: "BIM_BR - Req_COB_032"
          req.instrução: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F5 - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_COB_033
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F6 - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "null"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.04(\.[0-9]{2})*"
          ids.id: "BIM_BR - Req_COB_033"
          ids.nome: "BIM_BR - Req_COB_033"
          req.instrução: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F6 - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_COB_034
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F7 - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "null"
          req.cardinalidade: "required"
          req.classificação.sistema: "NBR-15965-3E"
          req.classificação.código: "Regex 3E\.14\.04(\.[0-9]{2})*"
          ids.id: "BIM_BR - Req_COB_034"
          ids.nome: "BIM_BR - Req_COB_034"
          req.instrução: "Em Fase: F7 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F7 - Requisito: Classificação exigida - Sistema declarado na ficha e fases do Apêndice C (RQ-6.12) - Código de nível superior admitido quando o sistema não detalhar (RQ-6.13), conferidos pelo requerente ou por IDS próprio do órgão."

    - Indivíduo:
        nome: Req_COB_035
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F0 - Requisito:  parte do Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.parte.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "IfcRelContainedInSpatialStructure → IfcBuildingStorey"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_035"
          ids.nome: "BIM_BR - Req_COB_035"
          req.instrução: "Em Fase: F0 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F0 - Requisito:  parte do Andar."

    - Indivíduo:
        nome: Req_COB_036
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F2 - Requisito:  parte do Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.parte.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "IfcRelContainedInSpatialStructure → IfcBuildingStorey"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_036"
          ids.nome: "BIM_BR - Req_COB_036"
          req.instrução: "Em Fase: F2 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F2 - Requisito:  parte do Andar."

    - Indivíduo:
        nome: Req_COB_037
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F3 - Requisito:  parte do Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.parte.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "IfcRelContainedInSpatialStructure → IfcBuildingStorey"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_037"
          ids.nome: "BIM_BR - Req_COB_037"
          req.instrução: "Em Fase: F3 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F3 - Requisito:  parte do Andar."

    - Indivíduo:
        nome: Req_COB_038
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F4 - Requisito:  parte do Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.parte.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "IfcRelContainedInSpatialStructure → IfcBuildingStorey"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_038"
          ids.nome: "BIM_BR - Req_COB_038"
          req.instrução: "Em Fase: F4 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F4 - Requisito:  parte do Andar."

    - Indivíduo:
        nome: Req_COB_039
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F5 - Requisito:  parte do Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.parte.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "IfcRelContainedInSpatialStructure → IfcBuildingStorey"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_039"
          ids.nome: "BIM_BR - Req_COB_039"
          req.instrução: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F5 - Requisito:  parte do Andar."

    - Indivíduo:
        nome: Req_COB_040
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F6 - Requisito:  parte do Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.parte.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "IfcRelContainedInSpatialStructure → IfcBuildingStorey"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_040"
          ids.nome: "BIM_BR - Req_COB_040"
          req.instrução: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F6 - Requisito:  parte do Andar."

    - Indivíduo:
        nome: Req_COB_041
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F7 - Requisito:  parte do Andar."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          req,parte.de: "IFCRELCONTAINEDINSPATIALSTRUCTURE"
          req.parte.de: "IFCBUILDINGSTOREY"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "IfcRelContainedInSpatialStructure → IfcBuildingStorey"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_041"
          ids.nome: "BIM_BR - Req_COB_041"
          req.instrução: "Em Fase: F7 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F7 - Requisito:  parte do Andar."

    - Indivíduo:
        nome: Req_COB_042
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F0 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Verificação_G - Requisito: Informação geométrica - Verificação de coordenação/inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_042"
          ids.nome: "BIM_BR - Req_COB_042"
          req.instrução: "Em Fase: F0 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Verificação_G - Requisito: Informação geométrica - Verificação de coordenação/inspeção, não IDS."

    - Indivíduo:
        nome: Req_COB_043
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F2 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Verificação_G - Requisito: Informação geométrica - Verificação de coordenação/inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·R"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_043"
          ids.nome: "BIM_BR - Req_COB_043"
          req.instrução: "Em Fase: F2 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Verificação_G - Requisito: Informação geométrica - Verificação de coordenação/inspeção, não IDS."

    - Indivíduo:
        nome: Req_COB_044
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Verificação_G - Requisito: Informação geométrica - Verificação de coordenação/inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "G·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_044"
          ids.nome: "BIM_BR - Req_COB_044"
          req.instrução: "Em Fase: F3 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Verificação_G - Requisito: Informação geométrica - Verificação de coordenação/inspeção, não IDS."

    - Indivíduo:
        nome: Req_COB_045
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Verificação_G - Requisito: Informação geométrica - Verificação de coordenação/inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_045"
          ids.nome: "BIM_BR - Req_COB_045"
          req.instrução: "Em Fase: F4 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Verificação_G - Requisito: Informação geométrica - Verificação de coordenação/inspeção, não IDS."

    - Indivíduo:
        nome: Req_COB_046
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Verificação_G - Requisito: Informação geométrica - Verificação de coordenação/inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_046"
          ids.nome: "BIM_BR - Req_COB_046"
          req.instrução: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Verificação_G - Requisito: Informação geométrica - Verificação de coordenação/inspeção, não IDS."

    - Indivíduo:
        nome: Req_COB_047
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Verificação_G - Requisito: Informação geométrica - Verificação de coordenação/inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_047"
          ids.nome: "BIM_BR - Req_COB_047"
          req.instrução: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Verificação_G - Requisito: Informação geométrica - Verificação de coordenação/inspeção, não IDS."

    - Indivíduo:
        nome: Req_COB_048
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F7 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Verificação_G - Requisito: Informação geométrica - Verificação de coordenação/inspeção, não IDS."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "E·3D·A"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_048"
          ids.nome: "BIM_BR - Req_COB_048"
          req.instrução: "Em Fase: F7 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: Verificação_G - Requisito: Informação geométrica - Verificação de coordenação/inspeção, não IDS."

    - Indivíduo:
        nome: Req_COB_049
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F3 - Requisito: de localização."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "IsExternal"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_049"
          ids.nome: "BIM_BR - Req_COB_049"
          req.instrução: "Em Fase: F3 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F3 - Requisito: de localização."
          req.pset: "Pset_RoofCommon"
          req.propriedade.nome: "IsExternal"

    - Indivíduo:
        nome: Req_COB_050
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F4 - Requisito: de localização."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "IsExternal"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_050"
          ids.nome: "BIM_BR - Req_COB_050"
          req.instrução: "Em Fase: F4 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F4 - Requisito: de localização."
          req.pset: "Pset_RoofCommon"
          req.propriedade.nome: "IsExternal"

    - Indivíduo:
        nome: Req_COB_051
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F5 - Requisito: de localização."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "IsExternal"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_051"
          ids.nome: "BIM_BR - Req_COB_051"
          req.instrução: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F5 - Requisito: de localização."
          req.pset: "Pset_RoofCommon"
          req.propriedade.nome: "IsExternal"

    - Indivíduo:
        nome: Req_COB_052
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F6 - Requisito: de localização."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "IsExternal"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_052"
          ids.nome: "BIM_BR - Req_COB_052"
          req.instrução: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F6 - Requisito: de localização."
          req.pset: "Pset_RoofCommon"
          req.propriedade.nome: "IsExternal"

    - Indivíduo:
        nome: Req_COB_053
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F4 - Requisito: de área neta."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "NetArea"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_053"
          ids.nome: "BIM_BR - Req_COB_053"
          req.instrução: "Em Fase: F4 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F4 - Requisito: de área neta."
          req.pset: "Qto_RoofBaseQuantities"
          req.propriedade.nome: "NetArea"

    - Indivíduo:
        nome: Req_COB_054
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F5 - Requisito: de área neta."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "NetArea"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_054"
          ids.nome: "BIM_BR - Req_COB_054"
          req.instrução: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F5 - Requisito: de área neta."
          req.pset: "Qto_RoofBaseQuantities"
          req.propriedade.nome: "NetArea"

    - Indivíduo:
        nome: Req_COB_055
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F6 - Requisito: de área neta."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "NetArea"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_055"
          ids.nome: "BIM_BR - Req_COB_055"
          req.instrução: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F6 - Requisito: de área neta."
          req.pset: "Qto_RoofBaseQuantities"
          req.propriedade.nome: "NetArea"

    - Indivíduo:
        nome: Req_COB_056
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F3 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F3 - Requisito: de área projetada."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "ProjectedArea"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_056"
          ids.nome: "BIM_BR - Req_COB_056"
          req.instrução: "Em Fase: F3 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F3 - Requisito: de área projetada."
          req.pset: "Qto_RoofBaseQuantities"
          req.propriedade.nome: "ProjectedArea"

    - Indivíduo:
        nome: Req_COB_057
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F4 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F4 - Requisito: de área projetada."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "ProjectedArea"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_057"
          ids.nome: "BIM_BR - Req_COB_057"
          req.instrução: "Em Fase: F4 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F4 - Requisito: de área projetada."
          req.pset: "Qto_RoofBaseQuantities"
          req.propriedade.nome: "ProjectedArea"

    - Indivíduo:
        nome: Req_COB_058
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F5 - Requisito: de área projetada."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "ProjectedArea"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_058"
          ids.nome: "BIM_BR - Req_COB_058"
          req.instrução: "Em Fase: F5 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F5 - Requisito: de área projetada."
          req.pset: "Qto_RoofBaseQuantities"
          req.propriedade.nome: "ProjectedArea"

    - Indivíduo:
        nome: Req_COB_059
        classe: BR.A.Cobertura
        Fatos:
          é.pertencente.a: "BR_Req_de_Cobertura"
          ids.seção.especificação: "especificação"
          método.revit: "Especificacao_BR"
          ids.descrição: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F6 - Requisito: de área projetada."
          ids.versão: "IFC4X3_ADD2"
          ids.entidade.classe: "IFCROOF"
          ids.cardinalidade.min: "1"
          ids.cardinalidade.max: "unbounded"
          req.atributo.nome: "ProjectedArea"
          req.cardinalidade: "required"
          ids.id: "BIM_BR - Req_COB_059"
          ids.nome: "BIM_BR - Req_COB_059"
          req.instrução: "Em Fase: F6 - Código: A-07 - Objeto: Cobertura ou telhado - Tratar: IDS_F6 - Requisito: de área projetada."
          req.pset: "Qto_RoofBaseQuantities"
          req.propriedade.nome: "ProjectedArea"

---
