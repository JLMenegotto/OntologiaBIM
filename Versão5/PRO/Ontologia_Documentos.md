---
type: Documentos
título: Arquivo de consulta do tema Documentos
autor: Prof. José Luis Menegotto (UFRJ/POLI/DEG)
data: 30/12/2026 15:15:24
---
```yaml

Ontologia:
  Informação:
          DataHora: "30/12/2026 15:03:34"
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

    - Classe: Arquivo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Digitalizados
        Niv4: Elemento.Digital
      Definição:
        pt: "Define um arquivo de projeto ou arquivo padrão de um aplicativo, podem ser rvt, dwg, dgn, ifc, etc..."
        es: "Define un archivo de proyecto o archivo por defecto de una aplicación, puede ser RVT, DWG, DGN, IFC, etc."
        en: "Defines a project file or default file of an application, it can be rvt, dwg, dgn, ifc, etc..."

    - Classe: Template
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Digitalizados
        Niv4: Elemento.Digital
      Definição:
        pt: "Define um arquivo utilizado como template, protótipo, modelo, podem ser rte, dwt, etc..."
        es: "Define un archivo usado como plantilla, prototipo, plantilla, puede ser rte, dwt, etc."
        en: "Defines a file used as a template, prototype, template, can be rte, dwt, etc..."

    - Classe: Aplicação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Digitalizados
        Niv4: Elemento.Digital
      Definição:
        pt: "Define um arquivo de uma aplicação. Pode ser Autolisp, Python, C#, etc.."
        es: "Define un archivo de una aplicación. Puede ser Autolisp, Python, C#, etc."
        en: "Defines a file of an application. It can be Autolisp, Python, C#, etc.."

    - Classe: Dados.Estruturados
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Digitalizados
        Niv4: Elemento.Digital
      Definição:
        pt: "Define um arquivo utilizado receptor de dados estruturados, podem ser txt, xml, etc..."
        es: "Define un archivo usado como receptor de datos estructurados, puede ser txt, xml, etc..."
        en: "Defines a file used as a structured data receiver, it can be txt, xml, etc..."

    - Classe: Dados.Não.Estruturados
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Digitalizados
        Niv4: Elemento.Digital
      Definição:
        pt: "Define um arquivo utilizado receptor de dados não estruturados, podem ser pdf, doc, videos, etc..."
        es: "Define un archivo utilizado como receptor de datos no estructurados, puede ser pdf, documento, vídeos, etc..."
        en: "Defines a file used as a receiver of unstructured data, can be pdf, doc, videos, etc..."

    - Classe: Biblioteca
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Digitalizados
        Niv4: Elemento.Digital
      Definição:
        pt: "Define uma biblioteca digital de elementos para o projeto."
        es: "Define una biblioteca digital de elementos para el proyecto."
        en: "Defines a digital library of elements for the project."

    - Classe: Chamada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Chamada
      Definição:
        pt: "Símbolo de Chamada de detalhe"
        es: "Símbolo de Llamada"
        en: "Callout Symbol"
      Elementos:
        categoria.revit: "[ OST_Callouts ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Chamada.Limite
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Chamada
      Definição:
        pt: "Delimitação de Detalhe de Chamada"
        es: "Delimitación de Detalles de Llamada"
        en: "Call Detail Delimitation"
      Elementos:
        categoria.revit: "[ OST_CalloutBoundary ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Chamada.Símbolo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Chamada
      Definição:
        pt: "Símbolo de Chamada de detalhe - cabeça"
        es: "Símbolo de Llamada - Cabeza"
        en: "Callout Symbol - Head"
      Elementos:
        categoria.revit: "[ OST_CalloutHeads ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Chamada.Linha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Chamada
      Definição:
        pt: "Símbolo de Chamada de detalhe - linha de chamada"
        es: "Símbolo de líder - Línea de guía"
        en: "Leader Symbol - Leader Line"
      Elementos:
        categoria.revit: "[ OST_CalloutLeaderLine ]"
        classe.ifc: "[ IfcAnnotationLEADER ]"

    - Classe: Nuvem.Revisão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Chamada
      Definição:
        pt: "Nuvem simbólica de revisão de detalhes"
        es: "Nube simbólica de revisión de detalles"
        en: "Symbolic cloud of detail review"
      Elementos:
        categoria.revit: "[ OST_RevisionClouds ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Nuvem.Revisão.Etiqueta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Chamada
      Definição:
        pt: "Nuvem simbólica de revisão de detalhes - Etiqueta textual ou Tag"
        es: "Reseña de Nube Simbólica de Detalle - Etiqueta o Etiqueta Textual"
        en: "Symbolic Cloud of Detail Review - Textual Label or Tag"
      Elementos:
        categoria.revit: "[ OST_RevisionCloudTags ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Simbolo.Corte
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Corte
      Definição:
        pt: "Vista de corte"
        es: "Vista de sección"
        en: "Section view"
      Elementos:
        categoria.revit: "[ OST_Sections ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Simbolo.Corte.Cabeça
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Corte
      Definição:
        pt: "Símbolo de corte - Cabeça"
        es: "Símbolo de corte - Cabeza"
        en: "Cutting Symbol - Head"
      Elementos:
        categoria.revit: "[ OST_SectionHeads ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Simbolo.Corte.Linha.Fina
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Corte
      Definição:
        pt: "Símbolo de corte - Linhas finas da cabeça"
        es: "Símbolo de corte - líneas finas de la cabeza"
        en: "Cutting Symbol - Thin Lines of Head"
      Elementos:
        categoria.revit: "[ OST_SectionHeadThinLines ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Simbolo.Corte.Linha.Média
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Corte
      Definição:
        pt: "Símbolo de corte - Linhas médias da cabeça"
        es: "Símbolo de corte - Líneas medias de la cabeza"
        en: "Cutting Symbol - Midlines of the Head"
      Elementos:
        categoria.revit: "[ OST_SectionHeadMediumLines ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Simbolo.Corte.Linha.Grossa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Corte
      Definição:
        pt: "Símbolo de corte - Linhas grossas da cabeça"
        es: "Símbolo de corte - Líneas de encabezado gruesas"
        en: "Cutting Symbol - Thick Head Lines"
      Elementos:
        categoria.revit: "[ OST_SectionHeadWideLines ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Simbolo.Corte.Linha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Corte
      Definição:
        pt: "Símbolo de corte - Linha de corte"
        es: "Símbolo de corte - Línea de corte"
        en: "Cutting Symbol - Cutting Line"
      Elementos:
        categoria.revit: "[ OST_SectionLine ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Simbolo.Corte.Linha.Quebrada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Corte
      Definição:
        pt: "Linha de corte interrompido"
        es: "Línea de corte interrumpida"
        en: "Interrupted cutting line"
      Elementos:
        categoria.revit: "[ OST_BrokenSectionLine ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Detalhe.Decalque
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Detalhe
      Definição:
        pt: "Decalque de imagem inserido"
        es: "Calcomanía de imagen insertada"
        en: "Inserted image decal"
      Elementos:
        categoria.revit: "[ OST_DecalElement ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Detalhe
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Detalhe
      Definição:
        pt: "Componente de detalhamento em 2D"
        es: "Componente de detallado en 2D"
        en: "2D Detailing Component"
      Elementos:
        categoria.revit: "[ OST_DetailComponents ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Detalhe.Linha.Oculta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Detalhe
      Definição:
        pt: "Componente de detalhamento em 2D - Linhas ocultas"
        es: "Componente de detallado 2D - Líneas ocultas"
        en: "2D Detailing Component - Hidden Lines"
      Elementos:
        categoria.revit: "[ OST_DetailComponentsHiddenLines ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Detalhe.Linha.Repetida
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Detalhe
      Definição:
        pt: "Linha de detalhe repetido"
        es: "Línea de detalle repetida"
        en: "Repeated detail line"
      Elementos:
        categoria.revit: "[ OST_RepeatingDetailLines ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Símbolo.Elevação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Elevação
      Definição:
        pt: "Símbolos de vistas"
        es: "Ver símbolos"
        en: "View symbols"
      Elementos:
        categoria.revit: "[ OST_Elev ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Símbolo.Elevação.Marca
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Elevação
      Definição:
        pt: "Símbolos de vistas - Marcas"
        es: "Ver símbolos - Marcas"
        en: "View Symbols - Brands"
      Elementos:
        categoria.revit: "[ OST_ElevationMarks ]"
        classe.ifc: "[ IfcAnnotationSYMBOL ]"

    - Classe: Marcador.Coodenada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Nível
      Definição:
        pt: "Símbolo de ponto de coordenadas"
        es: "Símbolo de punto de coordenadas"
        en: "Coordinate Point Symbol"
      Elementos:
        categoria.revit: "[ OST_SpotCoordinates ]"
        classe.ifc: "[ IfcAnnotationSURVEY ]"

    - Classe: Marcador.Coodenada.Símbolo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Nível
      Definição:
        pt: "Símbolos de ponto de coordenadas"
        es: "Símbolos de puntos de coordenadas"
        en: "Coordinate Point Symbols"
      Elementos:
        categoria.revit: "[ OST_SpotCoordinateSymbols ]"
        classe.ifc: "[ IfcAnnotationSURVEY ]"

    - Classe: Marcador.Cota
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Nível
      Definição:
        pt: "Marca da cotagem"
        es: "Comillas"
        en: "Quotation mark"
      Elementos:
        categoria.revit: "[ OST_SpotElevations ]"
        classe.ifc: "[ IfcAnnotationSURVEY ]"

    - Classe: Marcador.Cota.Símbolo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Nível
      Definição:
        pt: "Símbolos de marca da cotagem"
        es: "Símbolos de marca de verificación"
        en: "Tick Mark Symbols"
      Elementos:
        categoria.revit: "[ OST_SpotElevSymbols ]"
        classe.ifc: "[ IfcAnnotationSURVEY ]"

    - Classe: Marcador.Caimento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Nível
      Definição:
        pt: "Declividade "
        es: "Pendiente"
        en: "Slope"
      Elementos:
        categoria.revit: "[ OST_SpotSlopes ]"
        classe.ifc: "[ IfcAnnotationSURVEY ]"

    - Classe: Marcador.Caimento.Símbolo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Detalhamento
        Niv4: Símbolo.Nível
      Definição:
        pt: "Símbolos de declividade "
        es: "Símbolos de pendiente"
        en: "Slope symbols"
      Elementos:
        categoria.revit: "[ OST_SpotSlopesSymbols ]"
        classe.ifc: "[ IfcAnnotationSURVEY ]"

    - Classe: Dimensão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Dimensionamento
        Niv4: Símbolo.Cota
      Definição:
        pt: "Dimensão cotada"
        es: "Dimensión citada"
        en: "Dimension Quoted"
      Elementos:
        categoria.revit: "[ OST_Dimensions ]"
        classe.ifc: "[ IfcAnnotationDIMENSION ]"

    - Classe: Dimensão.Controle
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Dimensionamento
        Niv4: Símbolo.Cota
      Definição:
        pt: "Linha de controle da cota"
        es: "Líneas de control de dimensión"
        en: "Quota Control Line"
      Elementos:
        categoria.revit: "[ OST_DimLockControlLeader ]"
        classe.ifc: "[ IfcAnnotationDIMENSION ]"

    - Classe: Dimensão.Fraca
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Dimensionamento
        Niv4: Símbolo.Cota
      Definição:
        pt: "Dimensões de referências fracas"
        es: "Dimensión de referencia débil"
        en: "Weak Reference Dimensions"
      Elementos:
        categoria.revit: "[ OST_WeakDims ]"
        classe.ifc: "[ IfcAnnotationDIMENSION ]"

    - Classe: Dimensão.Estilo.Finalização.Cat.ID
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Cotas
      Definição:
        pt: "Estilo de elemento final da cota - Identificador único ID do estilo"
        es: "Estilo de elemento final de dimensión - ID de estilo de identificador único"
        en: "Dimension End Element Style - Unique Identifier Style ID"
      Elementos:
        categoria.revit: "[ OST_DSR_DimStyleHeavyEndCategoryId ]"
        classe.ifc: "[ IfcAnnotationDIMENSION ]"

    - Classe: Dimensão.Estilo.Finalização.ID
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Cotas
      Definição:
        pt: "Estilo de elemento final da cota - Identificador único ID do estilo"
        es: "Estilo de elemento final de dimensión - ID de estilo de identificador único"
        en: "Dimension End Element Style - Unique Identifier Style ID"
      Elementos:
        categoria.revit: "[ OST_DSR_DimStyleHeavyEndCatId ]"
        classe.ifc: "[ IfcAnnotationDIMENSION ]"

    - Classe: Padrão.Linha.Central
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Linhas
      Definição:
        pt: "Padrão das linhas de centro"
        es: "Patrón de líneas centrales"
        en: "Centerlines pattern"
      Elementos:
        categoria.revit: "[ OST_DSR_CenterlinePatternCatId ]"
        classe.ifc: "[ IfcAnnotationCONTOURLINE ]"

    - Classe: Linhas.Invisíveis
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Linhas
      Definição:
        pt: "Linhas invisíveis"
        es: "Líneas invisibles"
        en: "Invisible lines"
      Elementos:
        categoria.revit: "[ OST_InvisibleLines ]"
        classe.ifc: "[ IfcAnnotationCONTOURLINE ]"

    - Classe: Linhas.Projetadas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Linhas
      Definição:
        pt: "Linhas de arestas projetadas"
        es: "Líneas de aristas proyectadas"
        en: "Projected edge lines"
      Elementos:
        categoria.revit: "[ OST_LinesBeyond ]"
        classe.ifc: "[ IfcAnnotationCONTOURLINE ]"

    - Classe: Linhas.Isolamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Linhas
      Definição:
        pt: "Linhas de isolamentos"
        es: "Líneas de aislamiento"
        en: "Insulation lines"
      Elementos:
        categoria.revit: "[ OST_InsulationLines ]"
        classe.ifc: "[ IfcAnnotationCONTOURLINE ]"

    - Classe: Linhas.Centrais
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Linhas
      Definição:
        pt: "Linhas de centro"
        es: "Líneas centrales"
        en: "Centerlines"
      Elementos:
        categoria.revit: "[ OST_CenterLines ]"
        classe.ifc: "[ IfcAnnotationCONTOURLINE ]"

    - Classe: Linhas.C
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Linhas
      Definição:
        pt: "Linhas de centro CL"
        es: "Líneas centrales CL"
        en: "CL Centerlines"
      Elementos:
        categoria.revit: "[ OST_CLines ]"
        classe.ifc: "[ IfcAnnotationCONTOURLINE ]"

    - Classe: Linhas.Demolidas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Linhas
      Definição:
        pt: "Linhas de demolição"
        es: "Líneas de demolición"
        en: "Demolition lines"
      Elementos:
        categoria.revit: "[ OST_DemolishedLines ]"
        classe.ifc: "[ IfcAnnotationCONTOURLINE ]"

    - Classe: Linhas.Acima
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Linhas
      Definição:
        pt: "Linhas de projeção de arestas superiores"
        es: "Líneas de proyección de bordes superiores"
        en: "Top edge projection lines"
      Elementos:
        categoria.revit: "[ OST_OverheadLines ]"
        classe.ifc: "[ IfcAnnotationCONTOURLINE ]"

    - Classe: Linhas.Ocultas.Linhas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Linhas
      Definição:
        pt: "Linhas ocultas"
        es: "Líneas ocultas"
        en: "Hidden Lines"
      Elementos:
        categoria.revit: "[ OST_LinesHiddenLines ]"
        classe.ifc: "[ IfcAnnotationCONTOURLINE ]"

    - Classe: Linhas.Ocultas.Piso
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Linhas
      Definição:
        pt: "Linhas ocultas de pisos"
        es: "Líneas ocultas del suelo"
        en: "Hidden Floor Lines"
      Elementos:
        categoria.revit: "[ OST_HiddenFloorLines ]"
        classe.ifc: "[ IfcAnnotationCONTOURLINE ]"

    - Classe: Linhas.Ocultas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Linhas
      Definição:
        pt: "Linhas ocultas"
        es: "Líneas ocultas"
        en: "Hidden Lines"
      Elementos:
        categoria.revit: "[ OST_HiddenLines ]"
        classe.ifc: "[ IfcAnnotationCONTOURLINE ]"

    - Classe: Colunas.Linhas.Ocultas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Linhas
      Definição:
        pt: "Linhas ocultas de colunas estruturais"
        es: "Filas ocultas de columnas estructurales"
        en: "Hidden rows of structural columns"
      Elementos:
        categoria.revit: "[ OST_HiddenStructuralColumnLines ]"
        classe.ifc: "[ IfcAnnotationCONTOURLINE ]"

    - Classe: Fundação.Linhas.Ocultas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Linhas
      Definição:
        pt: "Linhas ocultas de fundações estruturais"
        es: "Líneas ocultas de cimientos estructurales"
        en: "Hidden lines of structural foundations"
      Elementos:
        categoria.revit: "[ OST_HiddenStructuralFoundationLines ]"
        classe.ifc: "[ IfcAnnotationCONTOURLINE ]"

    - Classe: Vigas.Linhas.Ocultas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Linhas
      Definição:
        pt: "Linhas ocultas de vigas estruturais"
        es: "Líneas ocultas de vigas estructurales"
        en: "Hidden lines of structural beams"
      Elementos:
        categoria.revit: "[ OST_HiddenStructuralFramingLines ]"
        classe.ifc: "[ IfcAnnotationCONTOURLINE ]"

    - Classe: Paredes.Linhas.Ocultas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Linhas
      Definição:
        pt: "Linhas ocultas de paredes"
        es: "Líneas ocultas de muros"
        en: "Hidden Lines of Walls"
      Elementos:
        categoria.revit: "[ OST_HiddenWallLines ]"
        classe.ifc: "[ IfcAnnotationCONTOURLINE ]"

    - Classe: Estilo.Linha.Trajeto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Linhas
      Definição:
        pt: "Estilo de linhas de instâncias"
        es: "Estilo de Instancia Row"
        en: "Instance Row Style"
      Elementos:
        categoria.revit: "[ OST_InstanceDrivenLineStyle ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Estilo.Marca.Centro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Marcas
      Definição:
        pt: "Estilo de marcas Ticks das linhas de centro"
        es: "Ticks tipo ticks en la línea central"
        en: "Ticks style centerline ticks"
      Elementos:
        categoria.revit: "[ OST_DSR_CenterlineTickMarkStyleId ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Estilo.Marca.Cota
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Marcas
      Definição:
        pt: "Marca Tick da cota - Identificador único ID do estilo"
        es: "Tick Mark de Cuota - Identificador único de ID de estilo"
        en: "Quota Tick Mark - Unique Style ID Identifier"
      Elementos:
        categoria.revit: "[ OST_DSR_DimStyleTickCategoryId ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Estilo.Marca.Interna
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Marcas
      Definição:
        pt: "Marca Tick interior - Identificador único ID do estilo"
        es: "Interior de la marca Tick - Identificador único de estilo"
        en: "Tick Brand Interior - Unique Style ID Identifier"
      Elementos:
        categoria.revit: "[ OST_DSR_InteriorTickMarkStyleId ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Estilo.Marca.Chamada
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Marcas
      Definição:
        pt: "Marca Tick da linha de chamada - Identificador único ID do estilo"
        es: "Marca de verificación de línea de llamada - Identificador único de ID de estilo"
        en: "Calling Line Tick Mark - Unique Style ID Identifier"
      Elementos:
        categoria.revit: "[ OST_DSR_LeaderTickMarkStyleId ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Estilo.Seta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Setas
      Definição:
        pt: "Cabeça de setas simbólicas"
        es: "Punta simbólica de flecha"
        en: "Symbolic arrows head"
      Elementos:
        categoria.revit: "[ OST_DSR_ArrowHeadStyleId ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Fonte.ID
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Textos
      Definição:
        pt: "Texto e linha de chamada - Fonte do texto"
        es: "Texto y Líder - Fuente del Texto"
        en: "Text and Leader - Text Source"
      Elementos:
        categoria.revit: "[ OST_DSR_LineAndTextAttrFontId ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Fonte.Categoria.ID
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Textos
      Definição:
        pt: "Texto e linha de chamada - Identificador único ID"
        es: "Texto y línea de guía - Identificador de ID único"
        en: "Text and Leader Line - Unique ID Identifier"
      Elementos:
        categoria.revit: "[ OST_DSR_LineAndTextAttrCategoryId ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Estilo.Importação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Estilização
        Niv4: De.Importação
      Definição:
        pt: "Estilo de objetos importados"
        es: "Estilizado de objetos importados"
        en: "Styling imported objects"
      Elementos:
        categoria.revit: "[ OST_ImportObjectStyles ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Dutos.Cores.Preenchidas.Legenda
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Legenda
        Niv4: Legenda.Cromática.Duto
      Definição:
        pt: "Legenda de dutos"
        es: "Leyenda del Conducto"
        en: "Duct Legend"
      Elementos:
        categoria.revit: "[ OST_DuctColorFillLegends ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Dutos.Cores.Preenchidas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Legenda
        Niv4: Legenda.Cromática.Duto
      Definição:
        pt: "Preenchimento de cor de dutos"
        es: "Relleno de Color de Conductos"
        en: "Duct Color Filling"
      Elementos:
        categoria.revit: "[ OST_DuctColorFills ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Tubos.Cores.Preenchidas.Legenda
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Legenda
        Niv4: Legenda.Cromática.Tubulação
      Definição:
        pt: "Tubulações - Legendas de cores"
        es: "Pipas - Leyendas de colores"
        en: "Pipes - Color Legends"
      Elementos:
        categoria.revit: "[ OST_PipeColorFillLegends ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Tubos.Cores.Preenchidas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Legenda
        Niv4: Legenda.Cromática.Tubulação
      Definição:
        pt: "Tubulações - Cores"
        es: "Pipes - Colores"
        en: "Pipes - Colors"
      Elementos:
        categoria.revit: "[ OST_PipeColorFills ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Ambiente.Cores.Preenchidas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Legenda
        Niv4: Legenda.Cromática.Ocupação
      Definição:
        pt: "Ambiente - preenchimento em color"
        es: "Entorno - relleno de color"
        en: "Environment - color filling"
      Elementos:
        categoria.revit: "[ OST_RoomColorFill ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Áreas.Cores.Preenchidas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Legenda
        Niv4: Legenda.Cromática.Ocupação
      Definição:
        pt: "Areas de ocupação da edificação - preenchimento de cores"
        es: "Áreas de ocupación de edificios - relleno de color"
        en: "Building occupation areas - color filling"
      Elementos:
        categoria.revit: "[ OST_AreaColorFill ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: MEP.Ambiente.Cores.Preenchidas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Legenda
        Niv4: Legenda.Cromática.Térmica
      Definição:
        pt: "MEP - Espaços AVAC - preenchimento de cores"
        es: "MEP - Espacios HVAC - Relleno de color"
        en: "MEP - HVAC Spaces - Color Fill"
      Elementos:
        categoria.revit: "[ OST_MEPSpaceColorFill ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: AVAC.Zonas.Cores.Preenchidas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Legenda
        Niv4: Legenda.Cromática.Térmica
      Definição:
        pt: "Zonas de AVAC - preenchimento de cor"
        es: "Zonas de AVAC - Relleno de color"
        en: "HVAC zones - color fill"
      Elementos:
        categoria.revit: "[ OST_HVAC_Zones_ColorFill ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Esquema.de.Cores
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Legenda
        Niv4: Legenda.Cromática
      Definição:
        pt: "Legendas - Esquema de cores"
        es: "Subtítulos - Esquema de colores"
        en: "Subtitles - Color Scheme"
      Elementos:
        categoria.revit: "[ OST_ColorFillSchema ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Componente.Legenda
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Legenda
        Niv4: Legenda.Cromática
      Definição:
        pt: "Legenda de componentes"
        es: "Legend de componentes"
        en: "Component Legend"
      Elementos:
        categoria.revit: "[ OST_LegendComponents ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Linhas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Modelado
        Niv4: Contornos
      Definição:
        pt: "Linhas"
        es: "Líneas"
        en: "Lines"
      Elementos:
        categoria.revit: "[ OST_Lines ]"
        classe.ifc: "[ IfcAnnotationCONTOURLINE ]"

    - Classe: Linhas.Nuvem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Modelado
        Niv4: Contornos
      Definição:
        pt: "Linhas - Linhas de nuvem de chamada"
        es: "Líneas - Líneas de Llamada a las Líneas de Nube"
        en: "Lines - Call Cloud Lines"
      Elementos:
        categoria.revit: "[ OST_CloudLines ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Linhas.Direção
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Modelado
        Niv4: Contornos
      Definição:
        pt: "Linha de direção das bordas"
        es: "Línea direccional de los bordes"
        en: "Direction line of the edges"
      Elementos:
        categoria.revit: "[ OST_DirectionEdgeLines ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Linhas.Genéricas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Modelado
        Niv4: Contornos
      Definição:
        pt: "Linhas genéricas"
        es: "Líneas genéricas"
        en: "Generic lines"
      Elementos:
        categoria.revit: "[ OST_GenericLines ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Deslocamentos.Elementos
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Modelado
        Niv4: Indefinidos
      Definição:
        pt: "Valor de deslocamento "
        es: "Valor de desplazamiento"
        en: "Displacement value"
      Elementos:
        categoria.revit: "[ OST_Displacement Elements ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Deslocamentos.Caminho
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Modelado
        Niv4: Indefinidos
      Definição:
        pt: "Caminho do deslocamento "
        es: "Trayectoria de desplazamiento"
        en: "Displacement path"
      Elementos:
        categoria.revit: "[ OST_Displacement Path ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Conector.Aberto.Warning
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Modelado
        Niv4: Indefinidos
      Definição:
        pt: "Advertência gráfica - Aberta"
        es: "Advertencia gráfica - Abierto"
        en: "Graphic warning - Open"
      Elementos:
        categoria.revit: "[ OST_GraphicalWarning_OpenConnector ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Imagem.Raster
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Modelado
        Niv4: Indefinidos
      Definição:
        pt: "Imagem raster ou bitmap inserida no modelo"
        es: "Imagen raster o bitmap insertada en el modelo"
        en: "Raster or bitmap image inserted into the model"
      Elementos:
        categoria.revit: "[ OST_RasterImages ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Símbolo.Drop.Rise
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Modelado
        Niv4: Indefinidos
      Definição:
        pt: "Símbolo de subida ou descida em tubos - Yin e Yang"
        es: "Símbolo de ascenso o descenso en tubos - Yin y Yang"
        en: "Symbol of ascent or descent in tubes - Yin and Yang"
      Elementos:
        categoria.revit: "[ OST_RiseDropSymbols ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Guia.de.Paginação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Modelado
        Niv4: Indefinidos
      Definição:
        pt: "Guias de eixos estruturais"
        es: "Guías de ejes estructurales"
        en: "Structural axis guides"
      Elementos:
        categoria.revit: "[ OST_GuideGrid ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Margem
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Pranchas
        Niv4: Margens
      Definição:
        pt: "Folhas ou pranchas"
        es: "Sábanas o tablas"
        en: "Sheets or planks"
      Elementos:
        categoria.revit: "[ OST_Sheets ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Prancha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Pranchas
        Niv4: Margens
      Definição:
        pt: "Folhas ou pranchas"
        es: "Sábanas o tablas"
        en: "Sheets or planks"
      Elementos:
        categoria.revit: "[ OST_Sheets ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Folha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Pranchas
        Niv4: Margens
      Definição:
        pt: "Folhas ou pranchas"
        es: "Sábanas o tablas"
        en: "Sheets or planks"
      Elementos:
        categoria.revit: "[ OST_Sheets ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Carimbo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Pranchas
        Niv4: Carimbos
      Definição:
        pt: "Carimbos e pranchas"
        es: "Sellos y tablas"
        en: "Stamps and boards"
      Elementos:
        categoria.revit: "[ OST_TitleBlock s ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Carimbo.Corte.Linha.Fina
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Pranchas
        Niv4: Carimbos
      Definição:
        pt: "Linhas finas de carimbos e pranchas"
        es: "Finas líneas de sellos y tablas"
        en: "Fine lines of stamps and boards"
      Elementos:
        categoria.revit: "[ OST_TitleBlock ThinLines ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Carimbo.Corte.Linha.Média
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Pranchas
        Niv4: Carimbos
      Definição:
        pt: "Linhas médias de carimbos e pranchas"
        es: "Líneas medias de sellos y cartones"
        en: "Medium lines of stamps and boards"
      Elementos:
        categoria.revit: "[ OST_TitleBlock MediumLines ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Carimbo.Corte.Linha.Grossa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Pranchas
        Niv4: Carimbos
      Definição:
        pt: "Linhas grossas de carimbos e pranchas"
        es: "Líneas gruesas de sellos y tablas"
        en: "Thick lines of stamps and boards"
      Elementos:
        categoria.revit: "[ OST_TitleBlock WideLines ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Revisões
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Pranchas
        Niv4: Carimbos
      Definição:
        pt: "Revisões de projeto"
        es: "Revisiones de diseño"
        en: "Design reviews"
      Elementos:
        categoria.revit: "[ OST_Revisions ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Revisões.Revisão
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Pranchas
        Niv4: Carimbos
      Definição:
        pt: "Revisões de projeto - Numeração "
        es: "Revisiones de diseño - Numeración"
        en: "Design Revisions - Numbering"
      Elementos:
        categoria.revit: "[ OST_RevisionNumberingSequences ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Padrão.Preenchimento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Preenchimentos
        Niv4: Hachuras
      Definição:
        pt: "Região com preenchimento de padrão lineal"
        es: "Región com relleno de patrón lineal"
        en: "Region with lineal pattern fill"
      Elementos:
        categoria.revit: "[ OST_FillPatterns ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Padrão.Hachura
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Preenchimentos
        Niv4: Hachuras
      Definição:
        pt: "Padrões de hachura "
        es: "Patrones de trampilla"
        en: "Hatch patterns"
      Elementos:
        categoria.revit: "[ OST_TilePatterns ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Região.Preenchida
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Preenchimentos
        Niv4: Máscaras
      Definição:
        pt: "Região com preenchimento de cor"
        es: "Región con relleno de color"
        en: "Region with color fill"
      Elementos:
        categoria.revit: "[ OST_FilledRegion ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Região.Máscara
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Preenchimentos
        Niv4: Máscaras
      Definição:
        pt: "Região de máscara gráfica"
        es: "Región de enmascaramiento gráfico"
        en: "Graphic masking region"
      Elementos:
        categoria.revit: "[ OST_MaskingRegion ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Combina.Todo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Relacionamento
        Niv4: Matches
      Definição:
        pt: "Coincidências"
        es: "Coincidencias"
        en: "Coincidences"
      Elementos:
        categoria.revit: "[ OST_MatchAll ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Combina.Anotação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Relacionamento
        Niv4: Matches
      Definição:
        pt: "Coincidências textuais"
        es: "Coincidencias textuales"
        en: "Textual coincidences"
      Elementos:
        categoria.revit: "[ OST_MatchAnnotation ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Combina.Detalhe
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Relacionamento
        Niv4: Matches
      Definição:
        pt: "Coincidências de detalhes"
        es: "Coincidencias de detalles"
        en: "Coincidences of details"
      Elementos:
        categoria.revit: "[ OST_MatchDetail ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Combina.Linha
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Relacionamento
        Niv4: Matches
      Definição:
        pt: "Coincidências - Linhas de coincidências"
        es: "Coincidencias - Líneas de coincidencia"
        en: "Coincidences - Coincidence Lines"
      Elementos:
        categoria.revit: "[ OST_Matchline ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Combina.Modelo
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Relacionamento
        Niv4: Matches
      Definição:
        pt: "Coincidências de modelos"
        es: "Coincidencias de modelos"
        en: "Model coincidences"
      Elementos:
        categoria.revit: "[ OST_MatchModel ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Combina.Perfil
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Relacionamento
        Niv4: Matches
      Definição:
        pt: "Coincidências de perfis"
        es: "Coincidencias de perfil"
        en: "Profile matches"
      Elementos:
        categoria.revit: "[ OST_MatchProfile ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Combina.Sítio
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Relacionamento
        Niv4: Matches
      Definição:
        pt: "Coincidências de componentes de situação"
        es: "Coincidencias de componentes de la situación"
        en: "Coincidences of situation components"
      Elementos:
        categoria.revit: "[ OST_MatchSiteComponent ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Tabela
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Planilhamento
        Niv4: Tabelas
      Definição:
        pt: "Tabela textual"
        es: "Tabla textual"
        en: "Textual table"
      Elementos:
        categoria.revit: "[ OST_Schedules ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Tabela.Painéis
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Planilhamento
        Niv4: Tabelas
      Definição:
        pt: "Esquemas de tabelas gráficas"
        es: "Disposiciones gráficas de tablas"
        en: "Graphical Table Layouts"
      Elementos:
        categoria.revit: "[ OST_PanelScheduleGraphics ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Tabela.Gráfica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Planilhamento
        Niv4: Tabelas
      Definição:
        pt: "Tabela gráfica"
        es: "Tabla gráfica"
        en: "Graphical table"
      Elementos:
        categoria.revit: "[ OST_ScheduleGraphics ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Tabela.Vistas
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Planilhamento
        Niv4: Tabelas
      Definição:
        pt: "Grupo de parãmetros de uma tabela"
        es: "Conjunto de parámetros de una tabla"
        en: "Set of parameters of a table"
      Elementos:
        categoria.revit: "[ OST_ScheduleViewParamGroup ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Tabela.Ramais
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Planilhamento
        Niv4: Tabelas
      Definição:
        pt: "Template de Tabelas de circuitos "
        es: "Plantilla de tablas de circuitos"
        en: "Circuit Tables Template"
      Elementos:
        categoria.revit: "[ OST_BranchPanelScheduleTemplates ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: RecortedeAnotação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Anotação
        Niv4: Area.Textual
      Definição:
        pt: "Anotação - espaço de corte textual"
        es: "Anotación - espacio de corte textual"
        en: "Annotation - textual cut space"
      Elementos:
        categoria.revit: "[ OST_AnnotationCrop ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: EspecialdeRecortedeAnotação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Anotação
        Niv4: Area.Textual
      Definição:
        pt: "Anotação - espaço de corte textual especial"
        es: "Anotación - espacio especial de recortes textuales"
        en: "Annotation - special textual cutout space"
      Elementos:
        categoria.revit: "[ OST_AnnotationCropSpecial ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Texto.Modelado
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Anotação
        Niv4: Anotações
      Definição:
        pt: "Textos 3D do modelo"
        es: "Textos de modelos 3D"
        en: "3D Model Texts"
      Elementos:
        categoria.revit: "[ OST_ModelText ]"
        classe.ifc: "[ IfcAnnotationTEXT ]"

    - Classe: Anotação.Textual
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Anotação
        Niv4: Anotações
      Definição:
        pt: "Notas textuais"
        es: "Notas textuales"
        en: "Textual notes"
      Elementos:
        categoria.revit: "[ OST_TextNotes ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Anotação.Genérica
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Anotação
        Niv4: Anotações
      Definição:
        pt: "Anotações genéricas"
        es: "Anotaciones genéricas"
        en: "Generic annotations"
      Elementos:
        categoria.revit: "[ OST_GenericAnnotation ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Anotação.Múltiple
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Anotação
        Niv4: Anotações
      Definição:
        pt: "Referências múltiplas textuais"
        es: "Múltiples referencias textuales"
        en: "Multiple textual references"
      Elementos:
        categoria.revit: "[ OST_MultiReferenceAnnotations ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Anotação.Estrutural
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Anotação
        Niv4: Anotações
      Definição:
        pt: "Anotações estruturais"
        es: "Anotaciones estructurales"
        en: "Structural annotations"
      Elementos:
        categoria.revit: "[ OST_StructuralAnnotations ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Etiqueta.Detalhe
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Anotação
        Niv4: Etiquetas
      Definição:
        pt: "Componente de detalhamento em 2D - Etiqueta textual ou Tag"
        es: "Componente de detallado 2D - Etiqueta o etiqueta textual"
        en: "2D Detailing Component - Textual Label or Tag"
      Elementos:
        categoria.revit: "[ OST_DetailComponentTags ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Etiqueta.KeyNote
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Anotação
        Niv4: Etiquetas
      Definição:
        pt: "Anotações chave - Etiqueta textual ou Tag"
        es: "Notas clave - Etiqueta o etiqueta textual"
        en: "Key Notes - Textual Tag or Tag"
      Elementos:
        categoria.revit: "[ OST_KeynoteTags ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Etiqueta.Grupos
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Anotação
        Niv4: Etiquetas
      Definição:
        pt: "Grupos do modelo - Etiqueta textual ou Tag"
        es: "Grupos de plantillas - Etiqueta o etiqueta textual"
        en: "Template Groups - Textual Label or Tag"
      Elementos:
        categoria.revit: "[ OST_ModelGroupTags ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Etiqueta.Categoria
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Anotação
        Niv4: Etiquetas
      Definição:
        pt: "Etiqueta textual ou Tag milticategoria"
        es: "Etiqueta textual o etiqueta Milticategoria"
        en: "Textual Label or Milticategoria Tag"
      Elementos:
        categoria.revit: "[ OST_MultiCategoryTags ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Etiqueta.Múltiple
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Anotação
        Niv4: Etiquetas
      Definição:
        pt: "Linhas de chamada múltiple - Etiqueta textual ou Tag"
        es: "Lineas de llamada múltiple - Etiqueta textual o Tag"
        en: "Multiple Leader Lines - Textual Tag or Tag"
      Elementos:
        categoria.revit: "[ OST_MultiLeaderTag ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Etiqueta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Anotação
        Niv4: Etiquetas
      Definição:
        pt: "Etiqueta textual ou Tag"
        es: "Etiqueta textual o tag"
        en: "Textual Label or Tag"
      Elementos:
        categoria.revit: "[ OST_Tags ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Etiqueta.Parede
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Anotação
        Niv4: Etiquetas
      Definição:
        pt: "Etiqueta textual ou Tag de Paredes"
        es: "Etiqueta textual o etiqueta de pared"
        en: "Textual Label or Wall Tag"
      Elementos:
        categoria.revit: "[ OST_WallTags ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Etiqueta.Porta
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Anotação
        Niv4: Etiquetas
      Definição:
        pt: "Etiqueta textual ou Tag de Portas"
        es: "Etiqueta textual o etiqueta de puerta"
        en: "Textual Label or Door Tag"
      Elementos:
        categoria.revit: "[ OST_DoorTags ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Etiqueta.Janela
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Anotação
        Niv4: Etiquetas
      Definição:
        pt: "Etiqueta textual ou Tag de Janelas"
        es: "Etiqueta textual o etiqueta de Windows"
        en: "Textual Label or Windows Tag"
      Elementos:
        categoria.revit: "[ OST_WindowTags ]"
        classe.ifc: "[ IfcAnnotation ]"

    - Classe: Domínio.Público
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Legallização
        Niv4: Licenças
      Definição:
        pt: "Licenciamento não é necessári. O documento é Domínio Público"
        es: "No se requiere licencia. El documento es de dominio público"
        en: "Licensing is not required. The document is Public Domain"

    - Classe: CCommons
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Legallização
        Niv4: Licenças
      Definição:
        pt: "Licença de Creative Commons"
        es: "Licencia Creative Commons"
        en: "Creative Commons License"

    - Classe: Direito.Autoral
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Legallização
        Niv4: Licenças
      Definição:
        pt: "Licença de direito autoral"
        es: "Licencia de derechos de autor"
        en: "Copyright License"

    - Classe: Direito.Industrial
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Legallização
        Niv4: Licenças
      Definição:
        pt: "Licença de direito industrial"
        es: "Licencia de Derecho Industrial"
        en: "Industrial Law License"

    - Classe: Lei
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Legallização
        Niv4: Governança
      Definição:
        pt: "Lei publicada no Brasil"
        es: "Derecho publicado en Brasil"
        en: "Law published in Brazil"

    - Classe: Decreto
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Legallização
        Niv4: Governança
      Definição:
        pt: "Decreto publicado no Brasil"
        es: "Decreto publicado en Brasil"
        en: "Decree published in Brazil"

    - Classe: Projeto.de.Lei
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Legallização
        Niv4: Governança
      Definição:
        pt: "Projeto de lei no Brasil"
        es: "Proyecto de ley en Brasil"
        en: "Bill in Brazil"

    - Classe: Guia
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Publicação
        Niv4: Empresarial
      Definição:
        pt: "Guia interna de procedimentos técnicos"
        es: "Guía interna de procedimientos técnicos"
        en: "Internal Guide to Technical Procedures"

    - Classe: Manual
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Publicação
        Niv4: Empresarial
      Definição:
        pt: "Manual interno de procedimentos técnicos"
        es: "Manual Interno de Procedimientos Técnicos"
        en: "Internal Manual of Technical Procedures"

    - Classe: Livro
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Publicação
        Niv4: Empresarial
      Definição:
        pt: "Livro técnico"
        es: "Libro técnico"
        en: "Technical book"

    - Classe: Treinamento
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Publicação
        Niv4: Empresarial
      Definição:
        pt: "Treinamento"
        es: "Formación"
        en: "Training"

    - Classe: Normativa
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Publicação
        Niv4: Empresarial
      Definição:
        pt: "Normativa"
        es: "Normativo"
        en: "Normative"

    - Classe: Apresentação
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Publicação
        Niv4: Empresarial
      Definição:
        pt: "Apresentações PowerPoint ou similares"
        es: "Presentaciones de PowerPoint o similares"
        en: "PowerPoint presentations or similar"

    - Classe: Fichário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Publicação
        Niv4: Empresarial
      Definição:
        pt: "Fichários internos"
        es: "Carpetas internas"
        en: "Internal binders"

    - Classe: Formulário
      Hierarquia:
        Niv1: Conceitos
        Niv2: Documentais
        Niv3: Elemento.de.Publicação
        Niv4: Empresarial
      Definição:
        pt: "Formulários internos"
        es: "Formas internas"
        en: "Internal forms"

    - Classe: Cliente.Individual
      Hierarquia:
        Niv1: Projeto
        Niv2: Processuais
        Niv3: Clientes
        Niv4: Tipo.de.Cliente
      Definição:
        pt: "Cliente individual"
        es: "Cliente individual"
        en: "Individual client"

    - Classe: Cliente.Corporativo
      Hierarquia:
        Niv1: Projeto
        Niv2: Processuais
        Niv3: Clientes
        Niv4: Tipo.de.Cliente
      Definição:
        pt: "Cliente corporativo"
        es: "Cliente corporativo"
        en: "Corporate client"

    - Classe: Cliente.Estatal
      Hierarquia:
        Niv1: Projeto
        Niv2: Processuais
        Niv3: Clientes
        Niv4: Tipo.de.Cliente
      Definição:
        pt: "Cliente estatal"
        es: "Cliente estatal"
        en: "State client"

    - Classe: Projeto.Negociado
      Hierarquia:
        Niv1: Projeto
        Niv2: Processuais
        Niv3: Projetos
        Niv4: Processo.do.Projeto
      Definição:
        pt: "Projeto está em negociação"
        es: "Proyecto en negociación"
        en: "Project under negotiation"

    - Classe: Projeto.Contratado
      Hierarquia:
        Niv1: Projeto
        Niv2: Processuais
        Niv3: Projetos
        Niv4: Processo.do.Projeto
      Definição:
        pt: "Projeto foi contratado"
        es: "El proyecto fue contratado"
        en: "Project was contracted"

    - Classe: Projeto.Finalizado
      Hierarquia:
        Niv1: Projeto
        Niv2: Processuais
        Niv3: Projetos
        Niv4: Processo.do.Projeto
      Definição:
        pt: "Projeto foi finalizado"
        es: "Proyecto finalizado"
        en: "Project completed"

    - Classe: Projeto.Andamento
      Hierarquia:
        Niv1: Projeto
        Niv2: Processuais
        Niv3: Projetos
        Niv4: Processo.do.Projeto
      Definição:
        pt: "Projeto está em andamento"
        es: "El proyecto está en marcha"
        en: "Project is underway"

    - Classe: Projeto.Cancelado
      Hierarquia:
        Niv1: Projeto
        Niv2: Processuais
        Niv3: Projetos
        Niv4: Processo.do.Projeto
      Definição:
        pt: "Projeto foi cancelado"
        es: "El proyecto fue cancelado"
        en: "Project was canceled"

    - Classe: Projeto.Concursado
      Hierarquia:
        Niv1: Projeto
        Niv2: Processuais
        Niv3: Projetos
        Niv4: Processo.do.Projeto
      Definição:
        pt: "Projeto participante de um concurso"
        es: "Proyecto participando en un concurso"
        en: "Project participating in a competition"

    - Classe: Projeto.Litigiado
      Hierarquia:
        Niv1: Projeto
        Niv2: Processuais
        Niv3: Projetos
        Niv4: Tipo.de.Projeto
      Definição:
        pt: "Projeto está em litígio"
        es: "El proyecto está en disputa"
        en: "Project is in dispute"

    - Classe: Projeto.Viabilidade
      Hierarquia:
        Niv1: Projeto
        Niv2: Processuais
        Niv3: Projetos
        Niv4: Tipo.de.Projeto
      Definição:
        pt: "Projeto definido como um estudo de viabilidade"
        es: "Proyecto definido como un estudio de viabilidad"
        en: "Project defined as a feasibility study"

    - Classe: Projeto.Preliminar
      Hierarquia:
        Niv1: Projeto
        Niv2: Processuais
        Niv3: Projetos
        Niv4: Tipo.de.Projeto
      Definição:
        pt: "Projeto definido como um estudo preliminar"
        es: "Proyecto definido como un estudio preliminar"
        en: "Project defined as a preliminary study"

    - Classe: Projeto.Básico
      Hierarquia:
        Niv1: Projeto
        Niv2: Processuais
        Niv3: Projetos
        Niv4: Tipo.de.Projeto
      Definição:
        pt: "Projeto definido como básico ou anteprojeto"
        es: "Proyecto definido como básico o borrador"
        en: "Project defined as basic or draft"

    - Classe: Projeto.Executivo
      Hierarquia:
        Niv1: Projeto
        Niv2: Processuais
        Niv3: Projetos
        Niv4: Tipo.de.Projeto
      Definição:
        pt: "Projeto em etapa de execução"
        es: "Proyecto en fase de ejecución"
        en: "Project in execution phase"

    - Classe: Projeto.Aprovação
      Hierarquia:
        Niv1: Projeto
        Niv2: Processuais
        Niv3: Projetos
        Niv4: Tipo.de.Projeto
      Definição:
        pt: "Projeto para aprovação por órgão competente (Prefeituras, Corpo de Bombeiros, Licenciamento ambiental, etc.)"
        es: "Proyecto para aprobación por la autoridad competente (Ayuntamientos, Bomberos, Licencias Ambientales, etc.)"
        en: "Project for approval by the competent authority (City Halls, Fire Department, Environmental Licensing, etc.)"

    - Classe: Equipe.Própria
      Hierarquia:
        Niv1: Projeto
        Niv2: Processuais
        Niv3: Projetos
        Niv4: Equipes
      Definição:
        pt: "Equipe Própria"
        es: "Equipo propio"
        en: "Own Team"

    - Classe: Equipe.Associada
      Hierarquia:
        Niv1: Projeto
        Niv2: Processuais
        Niv3: Projetos
        Niv4: Equipes
      Definição:
        pt: "Equipe Associada"
        es: "Equipo asociado"
        en: "Associated Team"

    - Classe: Equipe.Consultora
      Hierarquia:
        Niv1: Projeto
        Niv2: Processuais
        Niv3: Projetos
        Niv4: Equipes
      Definição:
        pt: "Equipe Consultora"
        es: "Equipo de consultoría"
        en: "Consulting Team"

    - Classe: Equipe.Colaboradora
      Hierarquia:
        Niv1: Projeto
        Niv2: Processuais
        Niv3: Projetos
        Niv4: Equipes
      Definição:
        pt: "Equipe Colaboradora"
        es: "Equipo colaborativo"
        en: "Collaborative Team"

    - Classe: Equipe.Terceirizada
      Hierarquia:
        Niv1: Projeto
        Niv2: Processuais
        Niv3: Projetos
        Niv4: Equipes
      Definição:
        pt: "Equipe Terceirizada"
        es: "Equipo subcontratado"
        en: "Outsourced Team"

  Individuos:
    - Indivíduo:
        nome: BR_NACIONAL
        classe: De.Especificação.BR
        Fatos:
          descrição: "Conteiner principal da Especificação mínima de requisitos BIM para projetos da administração publica (Em desenvolvimento)."

    - Indivíduo:
        nome: Projeto_01
        classe: Projeto.Concursado
        Fatos:
          nome: "Nome do projeto"
          descrição: "Representa indivíduo de documentos do Projeto 01"

    - Indivíduo:
        nome: ClienteA
        classe: Cliente.Corporativo
        Fatos:
          é.cliente: "Projeto_01"
          nome: "Nome do cliente do projeto"
          descrição: "Representa o cliente do Projeto 01"

    - Indivíduo:
        nome: Estudo_01
        classe: Projeto.Preliminar
        Fatos:
          é.pertencente.a: "Projeto_01"
          descrição: "Representa a etapa do Projeto 01"

    - Indivíduo:
        nome: Tp.Projeto
        classe: Projeto.Concursado
        Fatos:
          é.pertencente.a: "Projeto_01"
          descrição: "Representa o tipo de Projeto"

    - Indivíduo:
        nome: Proj.Revit
        classe: Arquivo
        Fatos:
          é.pertencente.a: "Projeto_01"
          descrição: "Documento com um projeto feito em Revit"
          versão: "2025"

    - Indivíduo:
        nome: Fam.Revit
        classe: Arquivo
        Fatos:
          é.pertencente.a: "Projeto_01"
          descrição: "Documento com uma família feita em Revit"
          versão: "2025"

    - Indivíduo:
        nome: Template.Arq
        classe: Template
        Fatos:
          é.usado.por: "Projeto_01"
          descrição: "Documento template de Arquitetura"
          versão: "2025"

    - Indivíduo:
        nome: Template.Est
        classe: Template
        Fatos:
          é.usado.por: "Projeto_01"
          descrição: "Documento template de Estrutura"
          versão: "2025"

    - Indivíduo:
        nome: Biblio_A
        classe: Biblioteca
        Fatos:
          é.usado.por: "Projeto_01"
          descrição: "Repositório da bliblioteca de símbolos"
          url: "c://Pasta_da_Biblioteca"

    - Indivíduo:
        nome: Folha.A0
        classe: Margem
        Fatos:
          é.pertencente.a: "Fam.Revit"
          é.pertencente.a: "Biblio_A"
          descrição: "Prancha de tamanho A0"
          categoria.revit: "[ OST_Sheets ]"
          tipo.revit: "Folha.01"

    - Indivíduo:
        nome: Folha.A1
        classe: Margem
        Fatos:
          é.pertencente.a: "Fam.Revit"
          é.pertencente.a: "Biblio_A"
          descrição: "Prancha de tamanho A1"
          categoria.revit: "[ OST_Sheets ]"
          tipo.revit: "Folha.02"

    - Indivíduo:
        nome: Folha.A2
        classe: Margem
        Fatos:
          é.pertencente.a: "Fam.Revit"
          é.pertencente.a: "Biblio_A"
          descrição: "Prancha de tamanho A2"
          categoria.revit: "[ OST_Sheets ]"
          tipo.revit: "Folha.03"

    - Indivíduo:
        nome: Folha.A3
        classe: Margem
        Fatos:
          é.pertencente.a: "Fam.Revit"
          é.pertencente.a: "Biblio_A"
          descrição: "Prancha de tamanho A3"
          categoria.revit: "[ OST_Sheets ]"
          tipo.revit: "Folha.04"

    - Indivíduo:
        nome: Folha.A4
        classe: Margem
        Fatos:
          é.pertencente.a: "Fam.Revit"
          é.pertencente.a: "Biblio_A"
          descrição: "Prancha de tamanho A4"
          categoria.revit: "[ OST_Sheets ]"
          tipo.revit: "Folha.05"

    - Indivíduo:
        nome: Folha.A5
        classe: Margem
        Fatos:
          é.pertencente.a: "Fam.Revit"
          é.pertencente.a: "Biblio_A"
          descrição: "Prancha de tamanho A5"
          categoria.revit: "[ OST_Sheets ]"
          tipo.revit: "Folha.06"

    - Indivíduo:
        nome: Carimbo.Ofi
        classe: Carimbo
        Fatos:
          é.pertencente.a: "Fam.Revit"
          é.pertencente.a: "Biblio_A"
          descrição: "Carimbo de projeto para prefeitura"
          categoria.revit: "[ OST_TitleBlocks ]"
          tipo.revit: "Carimbo.01"

    - Indivíduo:
        nome: Carimbo.Exe
        classe: Carimbo
        Fatos:
          é.pertencente.a: "Fam.Revit"
          é.pertencente.a: "Biblio_A"
          descrição: "Carimbo de projeto para Executivo"
          categoria.revit: "[ OST_TitleBlocks ]"
          tipo.revit: "Carimbo.02"

    - Indivíduo:
        nome: Carimbo.Cli
        classe: Carimbo
        Fatos:
          é.pertencente.a: "Fam.Revit"
          é.pertencente.a: "Biblio_A"
          descrição: "Carimbo de projeto de um Cliente"
          categoria.revit: "[ OST_TitleBlocks ]"
          tipo.revit: "Carimbo.03"

    - Indivíduo:
        nome: Carimbo.Bom
        classe: Carimbo
        Fatos:
          é.pertencente.a: "Fam.Revit"
          é.pertencente.a: "Biblio_A"
          descrição: "Carimbo de projeto para corpo de Bombeiros"
          categoria.revit: "[ OST_TitleBlocks ]"
          tipo.revit: "Carimbo.04"

    - Indivíduo:
        nome: Tag.Paredes
        classe: Etiqueta
        Fatos:
          é.pertencente.a: "Fam.Revit"
          é.pertencente.a: "Biblio_A"
          descrição: "Etiquetas para identificar paredes."
          categoria.revit: "[ OST_WallTags ]"
          tipo.revit: "Tag.01"

    - Indivíduo:
        nome: Tag.Portas
        classe: Etiqueta
        Fatos:
          é.pertencente.a: "Fam.Revit"
          é.pertencente.a: "Biblio_A"
          descrição: "Etiquetas para identificar portas."
          categoria.revit: "[ OST_DoorTags ]"
          tipo.revit: "Tag.02"

    - Indivíduo:
        nome: Tag.Janelas
        classe: Etiqueta
        Fatos:
          é.pertencente.a: "Fam.Revit"
          é.pertencente.a: "Biblio_A"
          descrição: "Etiquetas para identificar janelas."
          categoria.revit: "[ OST_WindowTags ]"
          tipo.revit: "Tag.03"

    - Indivíduo:
        nome: Tag.Colunas
        classe: Etiqueta
        Fatos:
          é.pertencente.a: "Fam.Revit"
          é.pertencente.a: "Biblio_A"
          descrição: "Etiquetas para identificar colunas."
          categoria.revit: "[ OST_StructuralColumnTags ]"
          tipo.revit: "Tag.04"

    - Indivíduo:
        nome: Tag.Vigas
        classe: Etiqueta
        Fatos:
          é.pertencente.a: "Fam.Revit"
          é.pertencente.a: "Biblio_A"
          descrição: "Etiquetas para identificar vigas."
          categoria.revit: "[ OST_StructuralFramingTags ]"
          tipo.revit: "Tag.05"

    - Indivíduo:
        nome: Tag.Lajes
        classe: Etiqueta
        Fatos:
          é.pertencente.a: "Fam.Revit"
          é.pertencente.a: "Biblio_A"
          descrição: "Etiquetas para identificar lajes."
          categoria.revit: "[ OST_FloorTags ]"
          tipo.revit: "Tag.06"

    - Indivíduo:
        nome: CCA
        classe: CCommons
        Fatos:
          descrição: "Exige atribuição ao autor original (Creative Commons Atribuição)."

    - Indivíduo:
        nome: CCZ
        classe: CCommons
        Fatos:
          descrição: "Nenhuma exigência de atribuição (Creative Commons Zero)."

    - Indivíduo:
        nome: Aberta
        classe: CCommons
        Fatos:
          descrição: "Exige atribuição de autoria e compartilhamento igual das bases pela mesma licença do Open Data Commons."

    - Indivíduo:
        nome: Dom.Público
        classe: Domínio.Público
        Fatos:
          descrição: "Nenhuma exigência de licenciamento. Documento em Domínio Público."

    - Indivíduo:
        nome: Marca.01
        classe: Direito.Industrial
        Fatos:
          descrição: "A Marca 01 é protegida por Legislação de Direito Industrial."

    - Indivíduo:
        nome: Patente.01
        classe: Direito.Industrial
        Fatos:
          descrição: "A Patente nº 01 é protegida por direito Industrial."

    - Indivíduo:
        nome: Registro.INPI.01
        classe: Direito.Industrial
        Fatos:
          descrição: "O Registro do INPI nº 01 é protegido por Legislação de Direito Industrial."

    - Indivíduo:
        nome: Registro.ISBN.01
        classe: Direito.Autoral
        Fatos:
          descrição: "O Livro 01 é protegido Legislação de Direito Autoral."

    - Indivíduo:
        nome: Lei.10257.2001
        classe: Lei
        Fatos:
          descrição: "Lei Federal conhecida como Estatuto da Cidade. Regulamenta arts. 182 e 183 da Constituição Federal. Estabelece Diretrizes gerais de política urbana."

    - Indivíduo:
        nome: Lei.09610.1998
        classe: Lei
        Fatos:
          descrição: "Altera, atualiza e consolida a legislação sobre direitos autorais e dá outras providências."

    - Indivíduo:
        nome: Lei.09279.1996
        classe: Lei
        Fatos:
          descrição: "Regula direitos e obrigações relativos à propriedade industrial."

    - Indivíduo:
        nome: Decreto.09983.2019
        classe: Decreto
        Fatos:
          é.quem.revogou: "Decreto.11888.2024"
          descrição: "Estabelece a Estratégia Nacional de Disseminação do BIM - Estratégia BIM BR."

    - Indivíduo:
        nome: Decreto.10306.2020
        classe: Decreto
        Fatos:
          descrição: "Estabelece o uso de BIM na execução direta ou indireta de obras e serviços de engenharia pelos órgãos e entidades da administração pública federal"

    - Indivíduo:
        nome: Decreto.11888.2024
        classe: Decreto
        Fatos:
          é.revogante.de: "Decreto.09983.2019"
          descrição: "Dispõe sobre a Estratégia Nacional de Disseminação do BIM no Brasil - Estratégia BIM BR e institui o Comitê Gestor da Estratégia do BIM BR."

---
